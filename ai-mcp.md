# AI Agents: MCP

- [Introduction](#introduction)
- [Using an MCP Server's Tools](#using-an-mcp-servers-tools)
    - [A Server Started as a Process](#a-server-started-as-a-process)
    - [A Server Reached Over HTTP](#a-server-reached-over-http)
    - [Servers in the Configuration](#servers-in-the-configuration)
    - [Choosing and Naming the Tools](#choosing-and-naming-the-tools)
    - [Tools That Change Something](#tools-that-change-something)
    - [Calling a Tool Yourself](#calling-a-tool-yourself)
    - [Timeouts and Errors](#timeouts-and-errors)
- [Offering Your Tools Over MCP](#offering-your-tools-over-mcp)
    - [Over Standard Input and Output](#over-standard-input-and-output)
    - [Over HTTP](#over-http)
    - [What Is Offered](#what-is-offered)
- [Testing](#testing)
- [Protocol Versions](#protocol-versions)

<a name="introduction"></a>
## Introduction

MCP, the Model Context Protocol, is an open way for programs to offer tools to agents. Many
products already ship an MCP server: issue trackers, documentation search, databases, file
systems, payment dashboards. With `venom-ai` your agents can use the tools of any of them as if
you had written the tools yourself, and you can offer your own tools and agents to other
programs the same way.

Both directions use nothing but Python's standard library: no extra package is installed.

```python
from venom_ai import Agent, McpClient

docs = McpClient.stdio('npx', ['-y', '@acme/docs-server'], prefix='docs_')


class SupportAgent(Agent):
    instructions = 'You help customers. Search the docs before you answer.'
    tools = [orderStatus, docs]
```

<a name="using-an-mcp-servers-tools"></a>
## Using an MCP Server's Tools

An `McpClient` is a connection to one server. Put it in an agent's `tools` and every tool the
server offers becomes a tool of that agent. The server is started, or reached, the first time an
agent needs it, and asked for its tools once.

<a name="a-server-started-as-a-process"></a>
### A Server Started as a Process

Most servers are programs your application starts and talks to over their standard input and
output. Give the command, its arguments, and any environment variables it needs:

```python
from venom_ai import McpClient

files = McpClient.stdio(
    'npx', ['-y', '@modelcontextprotocol/server-filesystem', 'storage/app/shared'],
    env={'LOG_LEVEL': 'error'},
    timeout=20,
)
```

On Windows a command such as `npx` is really `npx.cmd`; the client finds the right file for you.
When the client is closed, the server is asked to leave by closing its input, and is stopped if it
has not left after two seconds, together with any process it started. Every server still running
is closed when your application exits.

<a name="a-server-reached-over-http"></a>
### A Server Reached Over HTTP

A server that runs somewhere else is reached at its address. Pass the headers it asks for, such as
a token:

```python
crm = McpClient.http('https://crm.example.com/mcp', headers={'Authorization': 'Bearer ' + env('CRM_TOKEN')})
```

<a name="servers-in-the-configuration"></a>
### Servers in the Configuration

Instead of making clients in code, list the servers in `config/ai.py` and ask for them by name with
`Mcp.client()`:

```python
'mcp': {
    'servers': {
        'docs': {'command': 'npx', 'args': ['-y', '@acme/docs-server']},
        'crm': {'url': env('CRM_MCP_URL'), 'headers': {'Authorization': 'Bearer ' + env('CRM_TOKEN', '')}},
    },
},
```

```python
from venom_ai import Agent, Mcp


class SupportAgent(Agent):
    tools = [orderStatus, Mcp.client('docs'), Mcp.client('crm')]
```

An entry has a `command` (with `args`, `env` and `cwd`) or a `url` (with `headers`), and any of the
options in the next sections. Each client is made once and shared. Every tool's name starts with
its server's name (`docs_search`, `crm_search`), so two servers may both have a `search`.
`Mcp.tools()` returns the tools of every configured server, and `Mcp.close()` leaves them all.

<a name="choosing-and-naming-the-tools"></a>
### Choosing and Naming the Tools

A server may offer more tools than an agent should have. Choose with `only` or `excluding`, using
the names the server gives them, and put a `prefix` in front of every name:

```python
github = McpClient.stdio('github-mcp-server', ['stdio'], prefix='github_', only=['search_issues', 'get_issue'])
```

A name is made safe for every model provider: characters other than letters, digits, `_` and `-`
become `_`, and it is cut to 64 characters. The tool's description and input schema are the
server's own.

`client.tools()` takes the same options and returns the tools as a list, when two agents need
different tools of one server:

```python
class Triage(Agent):
    tools = [github.tools(only=['search_issues'])[0]]
```

<a name="tools-that-change-something"></a>
### Tools That Change Something

A server's tools are code you did not write, and what a server says about them is not proof. The
same rules as for your own [tools that change something](/docs/{{version}}/ai#tools-that-change-something)
apply, and you decide which tools they cover:

```python
crm = McpClient.http(
    env('CRM_MCP_URL'),
    writes=['create_note', 'update_contact'],   # the user is asked before these run
    needsApproval=['delete_contact'],           # your agent's approve() decides
    permission='crm:use',                       # the agent must have this permission
)
```

`writes` and `needsApproval` take a list of the server's tool names, `True` for every tool, or
`'hints'` for every tool the server does not itself mark as read-only. Nothing is marked by default.

<a name="calling-a-tool-yourself"></a>
### Calling a Tool Yourself

The client also works without an agent:

```python
with McpClient.stdio('npx', ['-y', '@acme/docs-server']) as docs:
    docs.listTools()                      # [{'name': 'search', 'description': ..., 'inputSchema': ...}]
    answer = docs.callTool('search', {'query': 'refund policy'})

answer.text          # every text part of the result, joined
answer.isError       # True when the tool reported a failure
answer.structured    # the structured result, when the server sent one
```

`connect()` and `close()` open and leave the connection by hand. After `connect()`, `serverInfo`,
`instructions` and `protocolVersion` say what the server told the client.

<a name="timeouts-and-errors"></a>
### Timeouts and Errors

Every request has a time limit, 30 seconds unless you pass `timeout`. `callTool()` also takes a
`timeout` of its own for one slow tool. A request that runs out of time raises `McpTimeout`, and
the server is told to stop working on it.

When a server's tool fails, the agent does not stop: the model is told what went wrong, in the
server's words, and may try again or answer without it. A server that cannot be reached, or that
exits, raises `McpDisconnected`, with the last lines the process wrote to its error output. A
process that exited is started again by the next call; the call that was interrupted is not sent
again, because nobody knows how far it got. Every MCP error is an `McpError`, which is an `AiError`.

<a name="offering-your-tools-over-mcp"></a>
## Offering Your Tools Over MCP

An `McpServer` offers your tools, and your agents, to any program that speaks MCP: a desktop AI
app, an IDE, another company's agent.

```python
# app/Ai/mcp.py
from venom_ai import McpServer
from app.Ai.Agents.SupportAgent import SupportAgent
from app.Ai.Tools.OrderStatus import orderStatus

server = McpServer('shop', tools=[orderStatus, SupportAgent], version='1.0.0',
                   instructions='Look up orders and answer questions about them.')
```

An agent in the list becomes one tool that takes a question, named `ask_support_agent`. It may look
things up but not change anything, exactly as when one of your own agents
[asks another](/docs/{{version}}/ai#agents-as-tools).

<a name="over-standard-input-and-output"></a>
### Over Standard Input and Output

A desktop app starts your server as a process. `venom ai:mcp` serves the `server` defined in
`app/Ai/mcp.py`:

```shell
venom ai:mcp
venom ai:mcp app.Ai.mcp:supportServer    # another module, or another name in it
venom ai:mcp --list                      # show the tools it offers, without serving
```

Point the desktop app at that command, run from your project's folder. While serving, standard
output carries MCP messages and nothing else: whatever your code prints goes to standard error.
The server stops when the app closes its input. Outside a Venom app, call `server.serveStdio()`.

<a name="over-http"></a>
### Over HTTP

`server.respond` is a route action. Put it in `routes/api.py`, so the web group's CSRF check does
not apply, and protect it with a token or your own middleware:

```python
# routes/api.py
from venom import Route
from app.Ai.mcp import server

Route.post('/mcp', server.respond)
```

```python
server = McpServer('shop', tools=[orderStatus], token=env('MCP_TOKEN'))
```

With `token` set, a request must send `Authorization: Bearer` and the token. A request from a web
page on another site is refused unless its origin is in `allowedOrigins`. Every message is one
POST; the server keeps nothing between requests, so it runs behind any number of workers.

`server.handleHttp(method, headers, body)` returns the status, headers and body, for use in any
other web framework.

<a name="what-is-offered"></a>
### What Is Offered

The program on the other side is outside your agents' confirmation step, so tools marked
`writes=True` or `needsApproval=True` are left out unless you pass `exposeWrites=True`. A tool that
asks for a permission is offered only when the permission is in `permissions`. Tools that take a
`context` input receive the server's `context`:

```python
server = McpServer('shop', tools=[orderStatus, refundOrder], permissions=['orders:read'],
                   context={'tenant': 'acme'})
```

A tool's arguments are checked against its inputs before it runs, and a failure is sent back as a
tool error the calling model can read and correct.

<a name="testing"></a>
## Testing

`Ai.preventStrayRequests()` also stops MCP servers from being started or reached. Stand a
configured server in with tools of your own, with no process and no network:

```python
from venom_ai import Ai, Mcp, ToolCall, tool


@tool
def search(query):
    """Search the docs."""
    return 'Refunds take five days.'


def test_the_agent_searches_the_docs():
    Mcp.fake('docs', [search])
    fake = Ai.fake([ToolCall('1', 'docs_search', {'query': 'refunds'}), 'Refunds take five days.'])

    SupportAgent().prompt('How long do refunds take?')

    fake.assertToolResult('docs_search', 'five days')
```

The fake is used even by an agent class that asked for `Mcp.client('docs')` before the test ran.
Call `Mcp.close()` after the test to forget it.

To test your own server, connect a client to it in the same process with `McpClient.to(server)`:

```python
def test_the_server_offers_order_status():
    client = McpClient.to(server)

    assert [tool['name'] for tool in client.listTools()] == ['orderStatus', 'ask_support_agent']
    assert 'shipped' in client.callTool('orderStatus', {'orderNumber': '1042'}).text
```

<a name="protocol-versions"></a>
## Protocol Versions

MCP has two kinds of revision. The newest (`2026-07-28`) keeps nothing between requests: every
request says which version it speaks. The earlier ones (`2025-11-25` and before) open with a
handshake. The client asks a server which kind it is and uses the newest revision both sides
speak, and the server answers clients of both kinds, so you do not choose. To pin a revision, pass
`protocol='2025-11-25'` to the client. Over HTTP, the client also handles servers of the earlier
kind that answer with a stream of events or give out a session.

> [!NOTE]
> The client offers the server nothing to call back: no sampling, no questions to the user. A tool
> that needs more input from the user returns an error saying so.
