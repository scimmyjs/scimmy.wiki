SCIMMY provides a singleton class, `SCIMMY.Messages`, that includes tools for constructing and consuming SCIM-compliant data messages to be sent to, or received from, a SCIM service provider. 

## Messages Classes

#### `SCIMMY.Messages.Error`
*   Formats exceptions to conform to the [HTTP Status and Error Response Handling](https://datatracker.ietf.org/doc/html/rfc7644#section-3.12) section of the SCIM protocol, ensuring HTTP status codes and scimType error detail keyword pairs are valid.
*   When used to parse service provider responses, throws a new instance of `SCIMMY.Types.Error` with details sourced from the message.

#### `SCIMMY.Messages.ListResponse`
*   Formats supplied service provider resources as [ListResponse messages](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2), handling pagination and sort when required.

#### `SCIMMY.Messages.PatchOp`
*   Parses [PatchOp messages](https://datatracker.ietf.org/doc/html/rfc7644#section-3.5.2), making sure all specified "Operations" are valid and conform with the SCIM protocol.
*   Provides a method to atomically apply PatchOp operations to a resource instance, handling any exceptions that occur along the way.