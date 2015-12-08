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

So typically when you perform an operation, the user experience flow will be following:

1. User accesses web form, and fills in the details
2. User submits form, operation is executed and user proceeds to next step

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