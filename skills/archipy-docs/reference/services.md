# ArchiPy Reference: Services and AppUtils bootstrap

Part of the bundled ArchiPy 5.x consumer reference; see `../reference.md` for the verified version, install, and project layout.

## AppUtils (FastAPI + gRPC)

```python
from archipy.helpers.utils.app_utils import AppUtils
from archipy.configs.base_config import BaseConfig

app = AppUtils.create_fastapi_app()              # config optional; reads global FASTAPI
server = AppUtils.create_grpc_app(BaseConfig.global_config())       # sync — config required
# server = AppUtils.create_async_grpc_app(config)                   # async
```

Do not hand-roll bare `FastAPI()` / `grpc.server()` when extras are installed. Prefer config flags for stock
middleware/interceptors (`OTEL.IS_ENABLED` / `OTEL.TRACES_ENABLED` / `OTEL.METRICS_ENABLED`,
`FASTAPI.GZIP_MIDDLEWARE_IS_ENABLED`, `GRPC_RATE_LIMIT.IS_ENABLED`). gRPC AppUtils installs traces and
`rpc.server.call.duration` metrics independently. Custom gRPC interceptors: `customized_interceptors=` on the gRPC
factories.

## Keycloak MCP tools (beta, ArchiPy 6.5+)

Install with `uv add "archipy[fastapi,mcp,keycloak]"`. Configure `KEYCLOAK__SERVER_URL`,
`KEYCLOAK__REALM_NAME`, `KEYCLOAK__CLIENT_ID` and `KEYCLOAK__TOKEN_VALIDATION__EXPECTED_AUDIENCE`.
See the [MCP tutorial](https://syntaxarc.github.io/ArchiPy/tutorials/mcp/) for host settings and client checks.

After initializing global config and creating the FastAPI app above, register each path explicitly.

```python
from archipy.adapters.keycloak.auth import get_authenticated_actor_and_owner
from archipy.adapters.keycloak.mcp import create_keycloak_mcp, mcp_auth
from archipy.models.dtos.keycloak import KeycloakGuardPolicyDTO

config = BaseConfig.global_config()
users = create_keycloak_mcp(app, config.KEYCLOAK, "/mcp/user")
admins = create_keycloak_mcp(app, config.KEYCLOAK, "/mcp/admin")
policy = KeycloakGuardPolicyDTO(required_scopes=frozenset({"identity.read"}))


@users.tool(auth=mcp_auth(**policy))
async def identity() -> dict[str, str]:
    """Return the caller and owner of the current request."""
    actor, owner = get_authenticated_actor_and_owner()
    return {
        "actor": actor.id,
        "actor_type": actor.type.value,
        "owner": str(owner.owner_uuid),
        "owner_type": owner.type.value,
    }


admins.tool(name="admin_identity", auth=mcp_auth(required_scopes=frozenset({"identity.admin"})))(identity)
```

Each registration calls the same function directly. FastAPI dependencies do not run for MCP calls.
Reuse `fastapi_auth(**policy)` and `grpc_auth(**policy)` for the same checks on other transports.
All required OAuth scopes must match. Use `required_roles` for roles and `required_permissions`
for UMA resource and scope pairs. The `openid` scope alone grants no application privileges.

For a subject check, pass `resource_type="users", resource_type_param="user_uuid"` to
`mcp_auth` on a tool accepting a top-level `user_uuid: str`. Discovery has no arguments.
Invocation checks the subject. Check stored ownership and delegation in the logic layer.

### Check access on both paths

| Application scopes | `/mcp/user` | `/mcp/admin` |
| --- | --- | --- |
| `identity.read` | `identity` | No tools |
| `identity.admin` | No tools | `admin_identity` |
| Both | `identity` | `admin_identity` |

For each denied case, check both `list_tools()` and a direct call by name with
`raise_on_error=False`. Assert that the result has `is_error` and that the handler never ran.
For delegated requests, check the outermost actor and the owner separately. A selected
organization owns the record even when a delegated client performs the action.
The scope `organization:*` does not select an owner.

## REST resource paths

Hierarchical, kebab-case, plural, UUID-typed parameters, version in the router prefix:

```python
from uuid import UUID

from fastapi import APIRouter

router = APIRouter(prefix="/api/v1")


@router.get("/users/{user_uuid}/campaigns/{campaign_uuid}/ad-groups/{ad_group_uuid}/ad-items/{ad_item_uuid}")
def get_ad_item(user_uuid: UUID, campaign_uuid: UUID, ad_group_uuid: UUID, ad_item_uuid: UUID) -> AdItemOutputDTO: ...
```

Audit columns: with JWT auth, `created_by*`/`updated_by*` = actor (`current_actor.id` / `act`) first, else token subject (`user_id` / `sub`) — never the
any path owner uuid (customer, merchant, admin, user… — that is the resource owner).

Literal segments are kebab-case (`ad-groups`); path parameter names stay `snake_case` Python identifiers. No verbs in
paths; the logic verifies each parent owns its child.


## Keycloak resources and prompts (beta, 6.6.0+)

Verify the installed ArchiPy version supports component authorization before generating this code.
Use the guarded HTTP server and a shared KeycloakGuardPolicyDTO from the app.

```python
from fastmcp import Context
from fastmcp.dependencies import CurrentContext
from archipy.adapters.keycloak.auth import get_authenticated_actor_and_owner
from archipy.adapters.keycloak.mcp import mcp_auth

guard = mcp_auth(**policy, resource_type="users", resource_type_param="user_uuid")


@users.resource("profiles://users/{user_uuid}", auth=guard)
async def profile(user_uuid: str, ctx: Context = CurrentContext()) -> str:
    await ctx.debug("Reading an authorized profile")
    actor, owner = get_authenticated_actor_and_owner()
    return await profile_logic.read_summary(user_uuid, actor=actor, owner=owner)


@users.prompt(auth=guard)
async def summarize(user_uuid: str) -> str:
    return f"Summarize profiles://users/{user_uuid}."
```

For fixed resources use `auth=mcp_auth(**policy)` without a target parameter.
Filter rows by verified owner in the logic layer. Record the actor separately for auditing.
Use CurrentContext for request operations. Never retain identity in session state.
Guarded resource reads set private cache scope and zero TTL. Disable shared caches for personalized results.
Test listing and direct reads or renders with own, foreign and missing targets. Repeat after transforms.
