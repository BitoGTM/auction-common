# auction-common

Shared npm library (`@jjmauction/common`) used by all auction-website microservices.

## Contains
- Custom error classes (BadRequestError, NotFoundError, etc.)
- Express middlewares (currentUser, requireAuth, errorHandler, validateRequest)
- NATS Streaming base classes (BaseListener, BasePublisher)
- Typed event interfaces (BidCreated, ListingCreated, PaymentCreated, etc.)

## Install
```bash
npm install
```

## Build and Publish
```bash
npm run build   # compiles TypeScript to /build
npm run pub     # bumps patch version, builds, and publishes to npm
```
