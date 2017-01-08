This is a light weight open source package for the **server** and **browser** (using module bundler). It's written in [TypeScript](https://www.typescriptlang.org), it's actively maintained, well tested and ready for production environments. The source code is available on [GitHub](https://github.com/xpepermint/objectschemajs) where you can also find our [issue tracker](https://github.com/xpepermint/objectschemajs/issues).

Contextable.js provides a mechanism for creating strongly-typed data objects with built-in logic for unified data validation and error handling. It has a simple and intuitive API and tends to be a powerful, magic-free, minimalistic and unopinionated framework for writing application data layers where you have a full control. It could be a perfect fit when writing an [Express.js](http://expressjs.com/) middleware, [GraphQL](http://graphql.org/) resolver or similar and it's easily extendable.

It provides two core classes:
* `Document` represents strongly-typed data object with properties.
* `Field` represents document's property.

Both classes can be used independently but most likely you will use only the `Document` class.

> We will be using TypeScript for code examples for the rest of the docs. If you haven't picked it up, [you should](https://www.typescriptlang.org)!