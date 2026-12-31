# Frequently Asked Questions

## Does a GitHub Raw URL automatically synchronize content into ChatGPT?
No. A Raw URL exposes the latest committed Markdown when fetched. Automatic refresh depends on the consuming platform's URL retrieval, caching, and synchronization capabilities.

## Is an API required to read public Markdown files?
No. Public Raw URLs can be fetched directly by a platform that supports external URL retrieval. An API integration is needed for managed synchronization, event-driven updates, authentication, or other custom behavior.

## Is the category taxonomy duplicated across modules?
No. `knowledge/CATEGORIES.md` is the only master taxonomy. Other modules may refer to it but must not reproduce its category list.

## Can this architecture support multiple specialist agents?
Yes, the manifest defines a specialist-agent contract and module-loading convention. Actual multi-agent orchestration still requires an execution host or runtime that implements delegation and tool permissions.

## Does adding a poster workflow generate or publish an image automatically?
No. The workflow specifies the task. Image generation, storage upload, and Instagram publishing require available tools or integrations and confirmed results.

## What happens when a module cannot be loaded?
The agent must not pretend it was loaded. It should explain the limitation and avoid tasks that depend on unavailable content.

**End of document.**
