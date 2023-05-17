### ResultException
_"ResultException"s_ are the common, generic base type for all exceptions thrown by the wsclient. If you don´t require a more detailed error handling, it is sufficient to handle all _"ResultException"s_ in a common catch:
```typescript
try {   
   let session: RestSession<RestDocument> = SessionFactory.createInstance(sessionContext, authProvider);
   ...
} catch (error) {
   let resultException: ResultException = error;
   let msg: string = resultException.getMessage();
   let clientError: WsclientError = resultException.getClientError();
   let errorCode: number = resultException.getErrorCode();
   let cause: Error | undefined = resultException.getCause();
}
```

### ClientResultException
A _"ClientResultException"_ is a subtype of a ResultException that indicates some fail state of your wsclient application. The error codes contained in a _"ClientResultException"_ must not be confused with the webPDF server error codes and are strictly limited to describing issues in the wsclient library.

You can find those error codes described [here](https://github.com/softvision-dev/webpdf-wsclient-typescript/blob/master/src/main/typescript/exception/WsclientError.ts).

### ServerResultException
A _"ServerResultException"_ describes a fail state of the webPDF server itself. The server encountered some error, while executing your request. You can find those error codes described [here](https://portal.webpdf.de/webPDF/help/doc/en/appendix/error_codes.html).

### AuthResultException
wsclient 9.0.0 introduced the ability to use custom TokenProviders for [OAuth2](https://github.com/softvision-dev/webpdf-wsclient-typescript/wiki/OAuth2) authorization. You have to provide some implementation of such an [OAuth2Provider](https://github.com/softvision-dev/webpdf-wsclient-typescript/blob/master/src/main/typescript/session/auth/OAuth2Provider.ts) and in doing so, you may encounter and rethrow any number of custom Exceptions.\
A _"AuthResultException"_ is a subtype of a ResultException that wraps those exceptions and stores the actual exception as it´s cause.