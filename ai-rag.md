# AI Documents and Search

- [Introduction](#introduction)
- [Configuration](#configuration)
- [Embeddings](#embeddings)
    - [Adding an Embedding Provider](#adding-an-embedding-provider)
- [Documents](#documents)
    - [Chunking](#chunking)
    - [Chunking Strategies](#chunking-strategies)
- [Vector Stores](#vector-stores)
    - [The Memory Store](#the-memory-store)
    - [The SQLite Store](#the-sqlite-store)
    - [The pgvector Store](#the-pgvector-store)
    - [Filters](#filters)
- [Retrievers](#retrievers)
    - [Adding Documents](#adding-documents)
    - [Searching](#searching)
- [Giving an Agent Your Documents](#giving-an-agent-your-documents)
- [Reranking](#reranking)
    - [The Lexical Reranker](#the-lexical-reranker)
    - [The Agent Reranker](#the-agent-reranker)
    - [Graph Search](#graph-search)
- [Events](#events)
- [Testing](#testing)

<a name="introduction"></a>
## Introduction

A model knows what it was trained on, not your help centre, your contracts or last week's
product notes. To answer from those, you store them in a form that can be searched by meaning,
and you give the agent a tool that searches them. This is often called retrieval augmented
generation, or RAG.

It takes four steps, and `venom-ai` has a piece for each:

1. Read a document and cut it into chunks: `Document.fromMarkdown(text).chunk()`.
2. Turn each chunk into a vector, a list of numbers that places texts about the same thing close
   together: `Ai.embed(text)`.
3. Keep the vectors, with each chunk's text and where it came from, in a vector store.
4. When a question comes in, embed it and find the closest chunks: `Retriever.search()`, or the
   tool that does it for an agent.

```python
from pathlib import Path
from venom_ai import Agent, Document, Retriever

helpCentre = Retriever(index='help_centre')

for page in Path('resources/help').glob('*.md'):
    helpCentre.add(Document.fromMarkdown(page.read_text(), {'source': page.name}))


class HelpAgent(Agent):
    instructions = 'Answer questions about our product. Search the help centre first, and answer only from what you find.'
    tools = [helpCentre.asTool()]


HelpAgent().prompt('How long does a refund take?')
```

The agent decides when to search and what to search for. What comes back is data it reads, the
same as the result of any other [tool](/docs/{{version}}/ai#tools).

<a name="configuration"></a>
## Configuration

`venom ai:install` writes two sections into `config/ai.py` for this page: the embedding provider,
and the vector store.

```python
'embeddings': {
    'default': env('AI_EMBEDDING_PROVIDER', 'openai'),

    'providers': {
        'openai': {
            'driver': 'openai',
            'key': env('OPENAI_API_KEY'),
            'model': env('OPENAI_EMBEDDING_MODEL', 'text-embedding-3-small'),
            'base_url': env('OPENAI_BASE_URL'),
        },
    },
},

'vectors': {
    'store': env('AI_VECTOR_STORE', 'sqlite'),
    'connection': env('AI_VECTOR_CONNECTION'),
},
```

The embedding provider is set apart from the chat provider on purpose. Anthropic has no
embeddings endpoint, so an application whose agents run on Claude still embeds its documents
with OpenAI, or with any server that speaks OpenAI's API (point `base_url` at it). Put the key in
`.env`:

```ini
OPENAI_API_KEY=your-key
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

> [!NOTE]
> A `config/ai.py` written before these sections existed still works: the embedding settings are
> read from the environment, and vectors are kept in memory until you add a `vectors` section.

<a name="embeddings"></a>
## Embeddings

`Ai.embed()` turns a text into a vector, or a list of texts into a list of vectors in the same
order:

```python
from venom_ai import Ai, cosineSimilarity

refund = Ai.embed('How do I get my money back?')
policies = Ai.embed(['Refunds take five days.', 'Orders ship on weekdays.'])

cosineSimilarity(refund, policies[0])   # higher: they are about the same thing
cosineSimilarity(refund, policies[1])   # lower
```

The second argument names an embedding provider from `embeddings.providers`, and `model=`
overrides its model for one call:

```python
Ai.embed('Hello', 'openai', model='text-embedding-3-large')
```

The OpenAI driver sends texts in batches of 100 and puts the vectors back in the order the texts
were given. Two more settings go in its config: `dimensions`, to ask for shorter vectors from
models that allow it, and `batch`, to change the batch size. A failed call raises a
`ProviderError`, the same as a failed chat call.

You rarely call `Ai.embed()` yourself: a retriever and [semantic recall](/docs/{{version}}/ai-memory#semantic-recall)
call it for you.

<a name="adding-an-embedding-provider"></a>
### Adding an Embedding Provider

An embedding driver is a class with one method: a list of texts in, one vector per text out.
Register it with `Ai.extendEmbeddings()`, in a service provider's `boot()`:

```python
from venom_ai import Ai, Embedder, ProviderError


class LocalEmbedder(Embedder):
    name = 'local'

    def embed(this, texts, model=None):
        try:
            return myModelServer.embed(texts, model or this.config.get('model'))
        except ConnectionError as error:
            raise ProviderError(str(error), retryable=True)


Ai.extendEmbeddings('local', lambda config: LocalEmbedder(config))
```

Then name it in `config/ai.py`:

```python
'embeddings': {
    'default': 'local',
    'providers': {
        'local': {'driver': 'local', 'model': 'small-embeddings'},
    },
},
```

<a name="documents"></a>
## Documents

A `Document` is a text and what you know about it. Make one from the kind of text you have:

```python
from venom_ai import Document

Document.fromText('Plain text.', {'source': 'notes.txt'})
Document.fromMarkdown(markdown, {'source': 'refunds.md'})
Document.fromHtml(page, {'url': 'https://example.com/help/refunds'})
Document.fromJson('{"plans": [...]}', {'source': 'plans.json'})
```

`fromHtml()` keeps the readable text of a page. Scripts and styles are dropped, headings stay
headings so the page can be cut by its sections, and the page's `<title>` goes into the metadata
as `title`. `fromJson()` takes JSON text, or a dict or list you have already parsed.

<a name="chunking"></a>
### Chunking

A model answers best from a few short passages about the question, so a long document is cut
into chunks before it is stored. `chunk()` returns a list of `Chunk` objects, each with `text`
and `metadata`:

```python
chunks = Document.fromMarkdown(markdown, {'source': 'refunds.md'}).chunk(size=800, overlap=100)

chunks[0].text       # '# Refunds\n\nRefunds take five days...'
chunks[0].metadata   # {'source': 'refunds.md', 'heading': 'Refunds', 'headings': ['Refunds'], 'chunk': 0}
```

Every chunk keeps the document's metadata, gains its own number as `chunk`, and gains whatever
its strategy knows about it, such as the headings above it. That is how a search result can say
where it came from.

`size` is the most a chunk holds, in characters (in tokens for the `token` strategy). It is 1,000
characters, or 250 tokens, when you leave it out. `overlap` repeats the end of one chunk at the
start of the next, so a thought that is cut in two is whole in one of them.

<a name="chunking-strategies"></a>
### Chunking Strategies

The first argument of `chunk()` chooses how the text is cut. Left out, it follows how the
document was made: markdown by heading, HTML by heading, JSON by keys, anything else recursively.

| Strategy | Cuts |
| --- | --- |
| `recursive` | On paragraphs, then lines, sentences and words, whatever it takes for each piece to fit. The best default for prose. |
| `character` | On one separator, `separator='\n\n'` unless you give another. A piece that is still too long is cut by length. |
| `sentence` | Between sentences. A sentence that fits is never cut. |
| `markdown` | By heading. Each chunk records its `heading` and the `headings` above it. A `#` inside a code block is not a heading. |
| `token` | By an estimate of tokens (about four characters to a token), for when a model's limit is what matters. |
| `html` | A page read with `fromHtml()`, by heading, as for markdown. |
| `json` | By keys and items. Each chunk is valid JSON and records its `path`. |

```python
document.chunk('sentence', size=500)
document.chunk('character', size=1200, separator='\n---\n')
document.chunk('token', size=300, overlap=30)
```

`estimateTokens(text)` gives the same estimate the token strategy uses, without calling a
provider.

<a name="vector-stores"></a>
## Vector Stores

A vector store keeps vectors in named indexes and finds the ones closest to a vector you give
it. Every store has the same methods:

```python
from venom_ai import Ai

store = Ai.vectors()   # the store set under 'vectors' in config/ai.py

store.createIndex('articles', dimensions=1536)
store.upsert('articles', vectors, metadata=[{'text': '...', 'section': 'billing'}], ids=['refunds-1'])

matches = store.query('articles', Ai.embed('How do refunds work?'), topK=5, filter={'section': 'billing'})

matches[0].id         # 'refunds-1'
matches[0].score      # 0.83, higher is closer
matches[0].metadata   # {'text': '...', 'section': 'billing'}
matches[0].text       # the metadata's 'text'

store.delete('articles', ids=['refunds-1'])
store.delete('articles', filter={'section': 'billing'})
```

| Method | Does |
| --- | --- |
| `createIndex(index, dimensions, metric='cosine')` | Makes an index. Making one that exists with the same size does nothing. The metric is `cosine`, `euclidean` or `dotproduct`. |
| `upsert(index, vectors, metadata=None, ids=None)` | Adds vectors, or replaces those whose id is already there. Returns the ids; they are made for you when you give none. |
| `query(index, vector, topK=10, filter=None, includeVectors=False, minScore=None)` | The closest entries, closest first. |
| `delete(index, ids=None, filter=None)` | Deletes by id, by filter, or both. Returns how many went. |
| `deleteIndex(index)`, `listIndexes()`, `hasIndex(index)` | Manage indexes. |
| `describeIndex(index)` | `{'dimensions': 1536, 'metric': 'cosine', 'count': 120}` |

An index name is letters, digits and underscores. A vector of the wrong size, or a different
number of ids than vectors, raises a `ValueError` that says which.

<a name="the-memory-store"></a>
### The Memory Store

`MemoryVectorStore()` keeps everything in the running process. It is gone when the process
ends, which makes it right for tests and scripts.

<a name="the-sqlite-store"></a>
### The SQLite Store

`SqliteVectorStore(path)` keeps every index in one SQLite file and needs nothing installed. In a
Venom app the file is `storage/framework/ai/vectors.sqlite`; set `'path'` under `vectors` to move
it. Each search reads the index and compares in Python, which is quick up to some tens of
thousands of chunks. Past that, use pgvector.

<a name="the-pgvector-store"></a>
### The pgvector Store

`PgVectorStore` keeps each index as a table in PostgreSQL with the
[pgvector](https://github.com/pgvector/pgvector) extension, through
[VenomORM](/docs/{{version}}/venomorm). The search and the filter both run in the database, and
each table gets an HNSW index so a search does not read every row:

```shell
pip install "venom-ai[pgvector]"
```

```ini
AI_VECTOR_STORE=pgvector
AI_VECTOR_CONNECTION=pgsql
```

`AI_VECTOR_CONNECTION` names a connection in `config/database.py`; empty means the default one.
The store runs `CREATE EXTENSION IF NOT EXISTS vector` the first time it is used, so the database
user needs the right to do that, or the extension must already be there. You can also make one
yourself:

```python
from venom_ai import PgVectorStore

store = PgVectorStore('pgsql')                     # a connection by name
store = PgVectorStore('pgsql', approximate=False)  # exact search, no HNSW index
```

> [!NOTE]
> VenomORM is imported only when a pgvector store is used. The memory and SQLite stores need
> nothing beyond Python.

<a name="filters"></a>
### Filters

All three stores take the same filters on metadata:

```python
{'section': 'billing'}                                   # equal
{'tags': 'refunds'}                                      # a list field that holds the value
{'section': {'$in': ['billing', 'orders']}}              # one of
{'section': {'$nin': ['internal']}}                      # none of
{'section': {'$ne': 'internal'}}                         # not equal
{'year': {'$gte': 2024, '$lt': 2026}}                    # comparisons: $gt, $gte, $lt, $lte
{'reviewedBy': {'$exists': True}}                        # the field is there
{'author.team': 'support'}                               # a field inside a field
{'$or': [{'section': 'billing'}, {'pinned': True}]}      # either
{'$and': [{'section': 'billing'}, {'year': 2025}]}       # both
{'$not': {'section': 'internal'}}                        # not this
```

Several fields in one dict must all match. `matchesFilter(metadata, filter)` tells you whether
one entry's metadata passes, which is handy when you write a store of your own.

<a name="retrievers"></a>
## Retrievers

A `Retriever` is one index of one vector store, with the embedder that fills and searches it. It
does the chunking, embedding and storing for you:

```python
from venom_ai import Retriever

helpCentre = Retriever(index='help_centre', topK=4)
```

| Argument | Default | Means |
| --- | --- | --- |
| `store` | `Ai.vectors()` | The vector store. |
| `index` | `'documents'` | The index in it. |
| `embedder` | The default | A name from `embeddings.providers`, or an `Embedder`. |
| `topK` | `5` | How many chunks a search returns. |
| `filter` | None | A [filter](#filters) every search uses. |
| `minScore` | None | Chunks scoring below this are left out. |
| `reranker` | None | A [reranker](#reranking). |
| `candidates` | `4` | With a reranker, the search reads this many times `topK` chunks for it to choose from. |
| `metric` | `'cosine'` | The metric the index is made with. |

<a name="adding-documents"></a>
### Adding Documents

`add()` takes texts, chunks or whole documents. A document is cut up first; `strategy=`, `size=`
and `overlap=` are passed to its `chunk()`, and `metadata=` is added to every entry:

```python
helpCentre.add(Document.fromMarkdown(markdown, {'source': 'refunds.md'}), size=600, overlap=60)
helpCentre.add(['Support is open from 9 to 5.', 'We do not ship on Sundays.'], metadata={'source': 'faq'})
```

The same text with the same metadata always gets the same id, so adding a document again
replaces its chunks instead of storing them twice. To remove a document, forget it by its
metadata:

```python
helpCentre.forget(filter={'source': 'refunds.md'})
```

Embedding costs money and time, so add documents when they change (in a
[queued job](/docs/{{version}}/queues) or a [console command](/docs/{{version}}/console)), not on
every request.

<a name="searching"></a>
### Searching

`search()` returns the closest chunks, best first, as `VectorMatch` objects:

```python
for match in helpCentre.search('How long does a refund take?'):
    print(match.score, match.metadata['source'], match.text)

helpCentre.search('refunds', topK=2, filter={'source': 'refunds.md'})
```

A filter given to `search()` is combined with the retriever's own: an entry must pass both.

<a name="giving-an-agent-your-documents"></a>
## Giving an Agent Your Documents

`asTool()` turns a retriever into a tool. The model writes the question; the search is yours:

```python
class HelpAgent(Agent):
    instructions = 'Answer from the help centre. If searchDocuments finds nothing, say you do not know.'
    tools = [helpCentre.asTool()]
```

The tool returns the passages with their score and metadata, or the sentence "Nothing relevant
was found." Its arguments:

| Argument | Default | Means |
| --- | --- | --- |
| `name` | `'searchDocuments'` | The tool's name, as the model sees it. Give each tool its own when an agent searches more than one index. |
| `description` | A general one | Tell the model what is in the index: "Search the help centre: refunds, shipping and accounts." |
| `allowFilter` | `False` | Let the model pass a metadata filter. Leave it off unless the model needs it. |
| `maxLength` | None | Cut each passage to this many characters before it goes back to the model. |

`vectorQueryTool()` makes the same tool in one line, without keeping the retriever:

```python
from venom_ai import vectorQueryTool

tools = [
    vectorQueryTool(index='help_centre', topK=3, description='Search the help centre.'),
    vectorQueryTool(index='contracts', name='searchContracts', description='Search signed contracts.'),
]
```

> [!WARNING]
> The tool searches everything in its index. When an index holds more than one customer's
> documents, put the customer in the retriever's own `filter` (built from the signed-in user, not
> from the model), and do not set `allowFilter`.

```python
def toolsFor(this):
    tenant = this.context['user'].tenantId
    return [Retriever(index='documents', filter={'tenant': tenant}).asTool()]
```

<a name="reranking"></a>
## Reranking

A vector search finds chunks about the same thing as the question, which is not always the chunk
that answers it. A reranker reads a wider set of matches and puts the best answers first. Give a
retriever one, and its search reads `candidates` times `topK` chunks for the reranker to choose
from:

```python
from venom_ai import LexicalReranker, Retriever

helpCentre = Retriever(index='help_centre', topK=4, reranker=LexicalReranker())
```

<a name="the-lexical-reranker"></a>
### The Lexical Reranker

`LexicalReranker(weight=0.5)` scores each match by the words it shares with the question, rare
words counting for more than common ones, and mixes that with the vector score. It calls no
model and costs nothing. `weight` is how much the words count, from 0 to 1. It helps most when
questions name things exactly: product names, error codes, order numbers.

<a name="the-agent-reranker"></a>
### The Agent Reranker

`AgentReranker` asks a model to mark how well each match answers the question, in one call for
all the matches, and mixes the marks with the vector score:

```python
from venom_ai import Agent, AgentReranker


class JudgeAgent(Agent):
    provider = 'openai'
    model = 'a-small-fast-model'


helpCentre = Retriever(index='help_centre', topK=4, reranker=AgentReranker(JudgeAgent, weight=0.7))
```

Give it an agent class or instance (a small, fast model is enough), or leave it out to use the
default provider. `weight` is how much the model's marks count, and `maxPassageLength` cuts each
passage before it is sent. When the call fails, the search still returns the matches in their
vector order and the `rerank_failed` event is sent.

To write your own, subclass `Reranker` and write `rerank(query, matches, topK=None)`, which
returns the matches in their new order.

<a name="graph-search"></a>
### Graph Search

`GraphRetriever` also follows how the chunks relate to each other. It reads the closest `pool`
chunks, links the ones that are alike (by `threshold`, from 0 to 1), and ranks a chunk higher
when it is linked to other chunks that match the question:

```python
from venom_ai import GraphRetriever

handbook = GraphRetriever(index='handbook', threshold=0.7, pool=20, topK=5)
```

It finds passages that answer a question together, where a plain search can return near copies
of the single closest one. It takes every argument a `Retriever` does.

<a name="events"></a>
## Events

These are sent to [`Ai.listen()`](/docs/{{version}}/ai#events) listeners:

| Name | When | Details |
| --- | --- | --- |
| `embedded` | Texts were embedded. | `embedder`, `count`, `tokens` |
| `rerank_failed` | The agent reranker's call failed; the vector order was kept. | `reranker`, `error` |

<a name="testing"></a>
## Testing

No test should call a real embedding provider. `Ai.fakeEmbeddings()` embeds without one, the same
way every time: texts that share words get vectors that are close, so a search in a test finds
what you would expect. Keep the vectors in memory with `Ai.useVectors()`:

```python
from venom_ai import Ai, Document, MemoryVectorStore, Retriever, ToolCall


class HelpAgentTest(TestCase):
    def setUp(this):
        super().setUp()
        Ai.restore()
        Ai.preventStrayRequests()
        this.embeddings = Ai.fakeEmbeddings()
        Ai.useVectors(MemoryVectorStore())

    def test_it_finds_the_refund_policy(this):
        helpCentre = Retriever(index='help_centre')
        helpCentre.add(Document.fromMarkdown('# Refunds\n\nRefunds take five days.'))

        assert 'five days' in helpCentre.search('How long do refunds take?')[0].text
        this.embeddings.assertEmbedded('How long do refunds take?')
```

The fake has these assertions:

| Assertion | Passes when |
| --- | --- |
| `assertEmbedded('refunds')` | an embedded text contained that text. |
| `assertEmbeddedCount(3)` | that many texts were embedded. |
| `assertNothingEmbedded()` | nothing was embedded. |

`Ai.fakeEmbeddings(vectors={'refund': [1, 0], 'shipping': [0, 1]})` decides the numbers for the
texts you list, and a function decides them for every text. With `Ai.preventStrayRequests()`,
code that reaches for a real embedding provider raises `StrayRequest`. `Ai.restore()` undoes the
fake and forgets the store you set.
