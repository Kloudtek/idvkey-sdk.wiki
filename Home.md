## Introduction

The IDVKey API and SDK (Software) allow you to allow your users/customers/employees/etc to use IDVKey to securely authenticate themselves with your website/service/organization/etc

We provide various SDKs that allow you easily integration with your preferred programming language, and application plugin/addons/modules to easily integrate with existing applications.

If we don't provide an SDK or plugin that fulfills your requirements, then you can create one yourself by using our [REST API](REST API).

## SDKs

[Java](Java SDK)  
PHP (Coming soon)

## Operation principles

With this SDK, you will be able to send notifications to your users, that he will be able to respond to. A typical example would be an approval notification which allows the user to securely confirm he approves a sensitive operation to be performed. See below for the full list of supported operations/notifications.

When sending a notification that expects a response in a context-sensitive operation (a typical example being to ask the user to approve a specific operation based on his inputs, like a bank transfer for example), this will require some changes to your UI flow.

So typically when you perform an operation, the operation flow will be following two steps:

1. User accesses web form, and fills in the details
1. Web server uses input to perform the operation, and returns an appropriate page afterwards (for example confirmation page)

When using IDVKey this operation will need to be done in three steps:

1. User accesses web form, and fills in the details
1. Server uses the input to send a request to the IDVKey API (ie. in the case of bank transfer it would request the user to approve "transfer from account XXXX to account YYYY for the amount of ZZZZ"), which will return an operation id. The server then needs to store those inputs in some manner (database, session, etc), and then send a redirect to the IDVKey servers for the approval to proceed (with a 'callback' url specified)
1. Once the approval has been completed, the IDVKey server will redirect the browser back to your website at the 'callback' url (the operation id will be appended as a request parameter 'opId'). The server then call the IDVKey api using the opId to verify if the operation has been approved or denied, and if approved it will use the opId to retrieve the operation details and proceed with the operation.

*In the future will provide a javascript library that will allow you to perform the same operation without having to persist the data in a database or session (by using AJAX technology)*

## Supported Operations

### Link user to your service

Before you are able to interact with a user's IDVKey, you need to submit a user link approval request. Once the user has approved the request, you will be able to perform all other supported operations

### Authenticate user

With this operation, you will be able to use IDVKey to securely authenticate himself with your service.

### Request approval

With this operation, you will be able to able to send an approval request to a user with a description of what he's approving, to which the user will be able to either approve or deny.

For example when your user asks to change his email address, you could send him an approval request saying 'Please confirm your change of email address to mynewemail@mail.com'.

### Generic notification (coming soon)

With this operation, you can send a notification where you can specify what will be displayed to the user, and optionally various data inputs for the user to send a response (buttons, text input fields, etc)