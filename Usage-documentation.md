Welcome to the Usage Documentation wiki page of the [`tng-gtk-vnv`](https://github.com/sonata-nfv/tng-gtk-vnv) repository.

This component's API is documented in a [Swagger 2.0 file](https://github.com/sonata-nfv/tng-gtk-vnv/blob/master/doc/swagger.json). The current version does not support any form of authentication, since it is supposed to work with the [API Gateway](https://github.com/sonata-nfv/tng-api-gtw/) component in fron of it.

We are using the [`sinatra`](http://sinatrarb.com/) way of representing `URL` parameters, i.e., `:api_root`, `:record_uuid`, etc.

For your convenience, this page is just the entry point to the remaining usage documentation pages.

* [Test descriptors queries](test-descriptors-queries);
* [Test plans queries](test-plans-queries);
* [Test results queries](test-results-queries);
* [Other endpoints](other-endpoints);