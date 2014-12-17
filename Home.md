remodel
=======

Very simple yet powerful and extensible Object Document Mapper for RethinkDB, written in Python.

## It is plain simple!

```python
from remodel.models import Model

class User(Model):
    pass
```

That's really everything you need to do to set up a model!

## Features

- schemaless;
- `dict` interface;
- full support for relations;
- indexes;
- convention over configuration;
- lazy-loading;
- caching;

## Installation

```bash
pip install remodel
```

## Motivation

The main reason for remodel's existence was the need of a light-weight Object-Document Mapper for RethinkDB, one that doesn't force you to ensure a document schema, one that provides a familiar interface and one that gracefully handles relations between models.

## Contributing

* Documentation: https://github.com/linkyndy/remodel/wiki
* Tracking issues: https://github.com/linkyndy/remodel/issues

## License

remodel is a [Andrei Horak](http://github.com/linkyndy) open source project, distributed under the MIT license.