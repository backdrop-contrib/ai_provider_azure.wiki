## AI Provider Azure

Connect Azure-hosted models to Backdrop for chat, image analysis, embeddings, or image generation. You choose which Azure deployments your site can use.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create the Azure deployments you want to use and store your Azure API key as an Authentication key in Backdrop. Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select the key in the Azure settings. Enter **Azure Resource Name** or **Custom Endpoint**, verify **API Version**, and enter one deployment per line in **Deployment Names / Model Mapping**. Save the settings.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

Azure routes requests by deployment name. Enter `deployment_name` or `alias=deployment_name` for each deployment. Backdrop uses the configured entries as the model catalog. An empty mapping produces an empty catalog. The API key is sent in the `api-key` header.

A resource name builds `https://{resource}.openai.azure.com/openai/deployments/{deployment}/...`. A custom endpoint overrides the resource URL for OpenAI-compatible Azure AI Studio serverless endpoints or private gateways. A URL containing `/v1` is used as an OpenAI-compatible base. A URL containing `/openai/deployments` is used as provided. The default `api-version` is `2024-10-21`.

Every deployment is offered for chat and tool calling. Use **Model Capabilities** at `admin/config/ai/settings/capabilities/azure` to assign vision, embedding, or image generation capabilities to eligible deployments. Start with a short request for the operation you assigned.

Chat supports streaming, JSON mode, and JSON schema responses on compatible deployments. If a reasoning deployment rejects `max_tokens` or `temperature`, the adapter retries once with `max_completion_tokens` and omits temperature. Text completions use the deployment's `completions` endpoint. Image generation sends `prompt`, `size`, and `n`. GPT Image models require API version `2025-04-01-preview` or later. Moderation and speech operations are unavailable.

If a request fails, compare the deployment name, endpoint, and API version with your Azure settings. Check that the deployment supports the requested operation even if its alias appears in the model picker.
