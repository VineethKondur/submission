# Part 3: Prompt Preparation

## Task 3.1: Comprehensive Prompt Documentation

### 1. beets

**GitHub Repo:** https://github.com/beetbox/beets
**PR repo:** https://github.com/beetbox/beets/pull/4199
**PR 1:** beets "Allow to configure which fields are used to find duplicates"

#### 3.1.1 Repository Context
beets is a music library manager built in Python. It helps users keep their music collections organized by automatically handling metadata things like track names, artist info, album details, year, and so on. Instead of manually renaming hundreds of files, beets let you define rules and it does the heavy lifting for you.

The main users are people who have large local music libraries and want them properly organized without doing everything by hand. It's popular among music collectors and developers who are comfortable using command-line tools. There's also a plugin system, so people can add features like duplicate detection, playlist management, or audio analysis depending on what they need.

The core problem beets solves is messy music metadata. When you have thousands of songs from different sources, you'll often end up with inconsistent filenames, missing album art, duplicate tracks, or wrong year tags. beets tackles this by using a metadata-first approach it looks up track information from online databases and organizes everything according to rules you set. The plugin architecture means you're not stuck with one fixed workflow; you can mix and match features based on how your library is structured.

#### 3.1.2 Pull Request Description
This PR is about making the duplicate detection feature in beets more flexible. Before this change, when beets looked for duplicate tracks, it used a fixed set of fields to compare songs you couldn't really change what it looked at. So if two songs had the same title and artist but different years, beets might or might not flag them as duplicates depending on what was hardcoded.

The change lets users pick which metadata fields beets should use when deciding if two tracks are duplicates. For example, someone might only care about matching on artist and title, while another user might want to also check the album name or the year. Now you can set that in the config file rather than digging into the source code.

The old model was straightforward but rigid it compared whatever fields the developer decided were important. The new model reads the user's configuration and uses those fields instead. If no configuration is provided, it falls back to the original default model so nothing breaks for existing users.

#### 3.1.3 Acceptance Criteria
1. When a user specifies custom fields in the config (for example, only artist and title), the duplicate detection should compare tracks using only those fields and ignore everything else.
2. When no custom fields are configured, the plugin should behave exactly like it did before this change default fields, default behavior, nothing breaks.
3. When a track is missing one of the configured fields (like the year tag is empty), the comparison should still run without throwing an error it should either skip that field or treat it as a non-match.
4. When multiple fields are configured together, the plugin should correctly identify a duplicate only when all the specified fields match across both tracks.
5. When a user puts an invalid or misspelled field name in the config (like tittle instead of title), the system should show a clear error message rather than silently failing or crashing midway through a scan.
6. The duplicate detection should still complete in a reasonable amount of time even on large libraries adding configurability shouldn't noticeably slow things down.

#### 3.1.4 Edge Cases
* **Missing metadata fields:** Many music files, especially older downloads, are missing tags like year or album. If someone configures those as matching fields, the code needs to handle None or empty string values without breaking. It should treat missing fields as "not a match" or skip the comparison for that field rather than crashing.
* **Invalid field names in config:** Users might typo a field name or use a field that beets doesn't actually support. The system needs to catch this early ideally during config loading rather than failing quietly or halfway through scanning a library. A descriptive error message is much more useful than a stack trace.
* **Large libraries with many near duplicate tracks:** If someone has 50,000 tracks and a lot of them share similar artist or title values, the duplicate query could get slow. The matching logic shouldn't do anything unnecessarily expensive inside a loop over every track.

#### 3.1.5 Initial Prompt
The codebase is beets, a Python based music library management tool. It uses a plugin system, and one of those plugins handles duplicate detection finding tracks or albums in your library that appear more than once based on their metadata.

Right now, the duplicate detection plugin compares tracks using a fixed set of metadata fields. There's no way for users to change which fields are used without modifying the source code. Your task is to change these so users can configure which fields are used for duplicate matching through beets' normal config file.

**What needs to be implemented:**
The plugin should read a list of field names from the user's configuration. When performing duplicate comparisons, it should use those fields instead of the hardcoded ones. If no fields are specified in the config, it should fall back to whatever the current default behavior is backward compatibility is important here.

The matching logic should be updated to dynamically build its comparison using whichever fields are configured. So instead of always checking artist, title, and album, it should check whatever the user has specified.

**Edge cases to handle:**
Some tracks will have missing or empty values for certain fields. If a configured field is missing from a track's metadata, the code should handle that gracefully don't let a None value cause a crash. Think about what the right behavior is: should a track with a missing field ever be considered a duplicate of one that has the field filled in?
Users might also put incorrect field names in their config. Add validation that checks the configured fields against the list of supported beets metadata fields and raises a clear, user-friendly error if something doesn't match. This should happen at startup or config load time, not in the middle of a scan.

**Testing requirements:**
Write tests that cover:
* Duplicate detection working correctly when custom fields are configured
* The default behavior still working when no fields are specified in config
* Behavior when a track is missing one of the configured fields
* An appropriate error being raised when an invalid field name is in the config
* Matching accuracy two tracks that share all configured fields should be flagged, and two tracks that differ on any configured field should not be

Keep the tests focused and readable. Each test case should test one specific behavior, not multiple things at once. The implementation should fit into the existing plugin structure without requiring major refactoring of unrelated parts of the codebase.

---

### 2. Archivematica

**GitHub Repo:** https://github.com/artefactual/archivematica
**PR repo:** https://github.com/artefactual/archivematica/pull/295
**PR 2:** Archivematica "ArchivesSpace: find_by_field uses new endpoint"

#### 3.1.1 Repository Context
Archivematica is an open-source platform built for digital preservation. It's used by institutions like museums, universities, libraries, and government archives that need to store digital files for the long term and make sure they stay accessible and authentic over time.

The system takes digital objects through a series of preservation steps ingesting files, extracting metadata, normalizing formats, packaging everything into archival containers, and storing them safely. It also connects to external systems that archivists use, one of the most common being ArchivesSpace, which is a dedicated archival management system for tracking collections and records.

The main problem Archivematica addresses is that digital files don't preserve themselves. File formats go obsolete, storage systems fail, and metadata gets lost. Archivematica tries to solve this by automating standardized preservation workflows so that institutions don't have to manage all this manually. Different parts of the system handle different tasks storage, indexing, format conversion, metadata handling and they communicate with each other and with external systems through defined interfaces.

#### 3.1.2 Pull Request Description
This PR updates the part of the Archivematica codebase that talks to ArchivesSpace. Specifically, it changes the find_by_field function to use a newer API endpoint instead of the old one it was previously calling.

APIs change over time older endpoints get deprecated, behaviour shifts slightly, or newer versions add features that make more sense to use. In this case, the ArchivesSpace API has a newer endpoint that should be used for field-based searches, and Archivematica wasn't using it yet.

Before the change, find_by_field was sending requests to the old endpoint. If you're running a newer version of ArchivesSpace, that endpoint might behave differently or return slightly different responses. After the change, it targets the updated endpoint, which is what current ArchivesSpace versions expect.

The core search behavior looking up archival records by a specific field value stays the same from the user's perspective. What changes is the underlying API call that makes it happen. Error handling also needs to account for the possibility that the new endpoint returns responses structured differently from the old one.

#### 3.1.3 Acceptance Criteria
1. When find_by_field is called, it should send the request to the updated ArchivesSpace endpoint, not the old one.
2. When a valid search returns results, those results should be parsed and returned correctly the same way they were before the endpoint change.
3. When the ArchivesSpace server is unreachable or returns an error response, the function should handle it without crashing the entire preservation workflow.
4. When the new endpoint returns a response format that differs from the old one, the response parsing logic should account for that correctly and not break.
5. When invalid field names or malformed queries are sent, the system should surface a useful error rather than failing silently.
6. The integration should continue working with the versions of ArchivesSpace that are currently supported by Archivematica.

#### 3.1.4 Edge Cases
* **Older ArchivesSpace installations:** Some institutions don't update their software frequently. If a site is running an older version of ArchivesSpace that doesn't support the new endpoint, the requests will fail. It's worth considering whether the code should detect this and fall back gracefully, or just document it clearly as a version requirement.
* **Network failures mid-request:** If the connection drops while waiting for a response, the code shouldn't leave the workflow in a broken state. Timeouts and connection errors should be caught and reported clearly.
* **Invalid search parameters:** If someone calls find_by_field with a field name that ArchivesSpace doesn't recognize, the API will probably return an error. The code should handle that response and give the caller something meaningful to work with rather than throwing a generic exception.

#### 3.1.5 Initial Prompt
The codebase is Archivematica, a digital preservation platform. It integrates with ArchivesSpace, an external archival management system, to search and retrieve archival records during preservation workflows.

There is a function called find_by_field that searches ArchivesSpace records by matching on a specific field. This function currently calls an older ArchivesSpace API endpoint. Your task is to update it to use the newer endpoint that current ArchivesSpace versions provide for the same purpose.

**What needs to change:**
Find where the API request is being built in the find_by_field function and update the endpoint URL to the new one. Review how the response is being parsed if the new endpoint returns a different response structure, update the parsing logic to match. The overall behavior of the function (searching by a field, returning matching records) should stay the same from the caller's perspective.

**Edge cases to handle:**
The new endpoint might format its response differently from the old one. Don't assume the response structure is identical check what the new endpoint actually returns and write the parsing code against that.
If the ArchivesSpace server is down or returns an HTTP error, the function should catch that and raise a meaningful exception rather than letting it propagate as an unhandled error. Network timeouts should also be handled.
If the search returns no results, that should be treated as a normal case (returning an empty list or equivalent), not as an error condition.

**Testing requirements:**
Write tests that cover:
* A successful search returning the expected results from the new endpoint
* The function handling an HTTP error response from ArchivesSpace
* The function handling a network timeout or connection failure
* A search that returns no results being handled cleanly
* Response parsing working correctly for the new endpoint's response format

Use mocking for the HTTP layer so the tests don't require a live ArchivesSpace instance to run.

---

### 3. aiokafka

**GitHub Repo:** https://github.com/aio-libs/aiokafka
**PR repo:** https://github.com/aio-libs/aiokafka/pull/193
**PR 3:** aiokafka "Added seek_to_beginning and seek_to_end API"

#### 3.1.1 Repository Context
aiokafka is a Python library for working with Apache Kafka using async/await syntax. Kafka is a distributed messaging system used in a lot of backend architectures for passing events between services, processing streams of data, or decoupling parts of a system. aiokafka is the async version of a Kafka client, which means it fits into Python applications that use asyncio and need non-blocking I/O.

The library is mainly used by backend developers building systems that process real-time data things like log aggregation, event-driven microservices, or streaming analytics. The key advantage of using aiokafka over a regular blocking client is that you can consume or produce Kafka messages without tying up a thread, which matters a lot in high-throughput applications.

The problem it solves is straightforward: Kafka doesn't have a native Python async client, so aiokafka fills that gap. It provides the same core features you'd expect sending messages, consuming from topics, managing offsets but implemented in a way that works with Python's asyncio event loop.

#### 3.1.2 Pull Request Description
This PR adds two new methods to aiokafka consumers: seek_to_beginning and seek_to_end. These let you move the consumer's read position directly to the start or end of a Kafka partition's message log.

In Kafka, each partition keeps a log of messages. Consumers track their position in that log using an offset number. Normally, you just consume forward from wherever you left off. But sometimes you need to jump either back to the beginning to reprocess old messages, or forward to the end to skip everything and only read new ones.

Before this PR, doing that in aiokafka required manually fetching offset information and updating the consumer's state yourself, which was more work than it should be. Other Kafka client libraries like the official Java client have always had these methods as first-class API features.

After this PR, you can just call await consumer.seek_to_beginning() or await consumer.seek_to_end() and it handles everything internally. Both methods support being called with specific partitions or across all assigned partitions at once.

#### 3.1.3 Acceptance Criteria
1. When seek_to_beginning is called, the consumer's offset for the specified partition(s) should be moved to the earliest available message.
2. When seek_to_end is called, the consumer's offset should be moved to the position after the last available message, meaning the next message consumed will be a brand new one.
3. When no partitions are specified, both methods should apply to all partitions currently assigned to the consumer.
4. When a partition has no messages in it, calling either seek method should not raise an error it should just set the offset to the appropriate empty-partition value.
5. When the broker is unreachable during a seek operation, the method should raise a meaningful exception rather than hanging or silently failing.
6. After a seek operation, normal message consumption should continue from the new offset without requiring any extra setup from the caller.

#### 3.1.4 Edge Cases
* **Empty partitions:** If a partition has never had any messages written to it, asking for the beginning offset might return 0 or behave differently depending on the broker version. The seek methods should handle this without erroring out.
* **Calling seek during active consumption:** If a consumer is mid-loop consuming messages when seek is called, the offset state needs to update cleanly. There shouldn't be a situation where some messages get consumed from the old position after the seek has already been applied.
* **Broker communication failures:** Both methods need to talk to the Kafka broker to get current offset values. If that request fails due to a timeout or connection drop, the error should surface to the caller clearly not get swallowed or turned into a generic unhelpful exception.
* **Seeking on unassigned partitions:** If someone calls seek_to_beginning with a partition that the consumer isn't currently assigned to, that should either raise a clear and descriptive error or be explicitly documented as unsupported behavior.

#### 3.1.5 Initial Prompt
The codebase is aiokafka, an async Python client for Apache Kafka. It provides consumer and producer classes that work with Python's asyncio. Your task is to add seek_to_beginning and seek_to_end methods to the consumer class.

**What needs to be implemented:**
Both methods should be async. They should accept an optional list of TopicPartition objects if partitions are provided, only those partitions should be seeked. If no partitions are provided, the operation should apply to all partitions currently assigned to the consumer.

Internally, the methods need to fetch the earliest or latest offset for each target partition from the Kafka broker using the appropriate offset listing API call, then update the consumer's internal offset state to match. After calling either method, the consumer should read from the new position on the next getone or getmany call.

**Edge cases to handle:**
If a partition has no messages, handle the broker's response for that case without raising an exception. If the broker request fails, let the exception propagate to the caller rather than silently swallowing it but make sure it's a meaningful exception type, not just a raw network error. If the provided partitions aren't assigned to this consumer, raise a clear descriptive error.

**Testing requirements:**
Write async tests using pytest-asyncio or equivalent that cover:
* seek_to_beginning repositioning the offset correctly for a single partition
* seek_to_end repositioning the offset correctly for a single partition
* Both methods working across multiple partitions at once
* Both methods working when called with no arguments, applying to all assigned partitions
* Behavior when a partition is empty
* Behavior when the broker request fails
* Consuming messages after a seek returning messages from the correct new position

Mock the broker communication layer so tests can run without a real Kafka instance.

---

### 4. MetaGPT

**GitHub Repo:** https://github.com/FoundationAgents/MetaGPT
**PR repo:** https://github.com/FoundationAgents/MetaGPT/pull/1172
**PR 4:** MetaGPT "Make RAG embedding configurable and add gpt-4-turbo in token_counter"

#### 3.1.1 Repository Context
MetaGPT is a Python framework that simulates a software development team using multiple AI agents. Instead of one big prompt doing everything, it breaks the work down across different roles there's an agent acting as a product manager, one as an architect, one as an engineer, and so on. These agents collaborate by passing messages and artifacts between each other to complete software tasks.

The framework is built for developers and AI researchers who want to explore how multi-agent systems can handle more complex tasks than a single-agent setup. It includes things like memory management, tool use, RAG (retrieval-augmented generation) for giving agents access to external knowledge, and support for different LLM backends.

The problem it's trying to solve is that a single AI agent often struggles with large, multi-step tasks it loses context, makes inconsistent decisions, or can't handle the full scope. MetaGPT works around this by dividing responsibility across specialized agents, similar to how a real software team operates. The RAG component specifically helps agents retrieve relevant information without having to fit everything into a single context window.

#### 3.1.2 Pull Request Description
This PR makes two related improvements to MetaGPT's infrastructure layer.

The first part is about the RAG embedding setup. Previously, the embedding model used in the RAG pipeline was either hardcoded or not easily swappable through configuration. If you wanted to use a different embedding provider say, switching from OpenAI embeddings to a locally hosted model you'd need to change source code. This PR adds configuration support so you can specify the embedding model in the config file instead.

The second part adds GPT-4 Turbo to the token counting system. Token counting is used to estimate how many tokens a piece of text will use with a given model, which matters for staying within context limits and estimating API costs. GPT-4 Turbo has different context window characteristics compared to earlier GPT-4 variants. Before this PR, the token counter either didn't recognize GPT-4 Turbo at all or lumped it in with regular GPT-4, which could give inaccurate counts.

These two changes are independent of each other functionally but are grouped together in this PR since they're both small infrastructure improvements to the same layer of the framework.

#### 3.1.3 Acceptance Criteria
1. When an embedding model is specified in the config, the RAG pipeline should use that model instead of whatever was previously hardcoded or set as default.
2. When no embedding model is specified in the config, the RAG pipeline should fall back to the previous default behavior without errors.
3. When GPT-4 Turbo is passed to the token counter, it should return accurate token counts using the correct tokenizer for that model.
4. When an unsupported or unrecognized embedding provider is specified in the config, the system should raise a clear error at initialization time rather than failing silently later during a workflow.
5. All existing agents and workflows that use RAG should continue to work after this change no breaking changes to the interface.
6. The token counter should continue to work correctly for all previously supported models after GPT-4 Turbo support is added.

#### 3.1.4 Edge Cases
* **Missing embedding config key:** If someone has a config file that doesn't include an embedding section at all, the system shouldn't crash on startup. It needs a sensible default and clear behavior when the config key is absent.
* **Unsupported embedding provider name:** If someone typos the provider name or uses one that isn't implemented, the error should be caught early and reported clearly not surface as an obscure import error or attribute exception deep in the stack.
* **GPT-4 Turbo model name variants:** GPT-4 Turbo might be referred to by different names depending on the API version things like gpt-4-turbo, gpt-4-turbo-preview, or similar. The token counter should handle these variants consistently and not fail on a name it hasn't seen before.
* **Embedding dimension mismatches:** Different embedding models produce vectors of different sizes. If someone switches from one model to another mid-project, the stored embeddings might no longer match the new model's output dimensions. While this can't always be fully prevented in code, at least the error when it happens should be informative and point clearly to the cause.

#### 3.1.5 Initial Prompt
The codebase is MetaGPT, a multi-agent AI framework. It has a RAG pipeline used by agents to retrieve relevant context, and a token counting module used to estimate token usage for LLM API calls. This task has two independent parts.

**Part 1 Configurable RAG embeddings:**
Find where the embedding model is currently set up in the RAG pipeline and change it so the model can be specified through the configuration system. The config should accept an embedding provider or model name. When the config value is present, that model should be initialized and used. When it's absent, fall back to whatever the current default is.

Add validation so that an unrecognized provider name produces a clear early error rather than a hard-to-debug failure later in the pipeline.

**Part 2 GPT-4 Turbo in token counter:**
Find the token counting module and add support for GPT-4 Turbo. This likely means adding the model name or multiple name variants like gpt-4-turbo and gpt-4-turbo-preview to whatever mapping or lookup the module uses to select the right tokenizer. Make sure the tokenizer being used is actually correct for GPT-4 Turbo and not just inherited from a generic GPT-4 fallback.

**Edge cases to handle:**
For embeddings: missing config key, unrecognized provider name, and the scenario where an agent tries to use RAG before the embedding model has finished initializing.
For token counting: handling multiple GPT-4 Turbo name variants, and deciding what happens when a completely unrecognized model name is passed in should it raise an error or fall back to a safe default?

**Testing requirements:**
For embeddings:
* Correct model is used when a valid provider is configured
* Default behavior works when no embedding is configured
* Clear error is raised for an invalid provider name

For token counting:
* GPT-4 Turbo returns correct token counts
* All previously supported models still work correctly
* Behavior for unrecognized model names is consistent and documented