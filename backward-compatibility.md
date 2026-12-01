# Best practices for backward compatibility

To help you integrate and use the ModelArk API more reliably, this topic describes ModelArk's general guidance on backward compatibility and recommended best practices.

## Scope

This guidance applies to the following:

* REST APIs.

* ModelArk official SDKs.

* Model families.

## Compatibility notes

ModelArk strives to avoid introducing incompatible API changes within the same major version to reduce the impact of protocol evolution on existing integrations.

Model output and prompt behavior are inherently uncertain, and prompt behavior and model performance may vary by model version. To obtain more stable model output, we recommend using a fixed model version, and evaluating and validating it based on your actual business scenarios.

## Common backward\-compatible changes

The following changes are usually backward\-compatible:

* Add new API endpoints.

* Add new optional request parameters.

* Add parameters to JSON response objects or event data.

* Change the order in which parameters are returned in JSON response objects.

* Change the length or format of opaque strings such as resource identifiers.

* Add new event types to streaming APIs.

## Best practices

To adapt to future API evolution, we recommend that you follow these principles when developing clients:

* **Support new parameters and values**: Ignore unrecognized response parameters, and provide compatible handling for unknown enum values. Unless required by your business, we do not recommend strict validation of the entire JSON response.

* **Process results by streaming event phase**: The creation phase and completion phase may provide different parameter values. Read the results based on the event description for the corresponding API.

* **Rely on published API contracts**: Pass only request parameters required by your business, and do not rely on undocumented parameters or behavior.

* **Use stable information to handle errors**: Handle errors based on stable structures such as HTTP status codes and error codes, and do not rely on the exact wording of error messages.

* **Avoid relying on response representation**: Do not rely on the order of JSON parameters, or on the fixed length or fixed format of opaque strings such as resource identifiers.

## Stay tuned

For compatibility\-related updates, see [Product updates](product-update-announcements.md), [Model releases](model-release-announcement.md), [Model deprecations](model-deprecation-notice.md) and [API schema upgrade notice](api-schema-upgrade-notice.md).
