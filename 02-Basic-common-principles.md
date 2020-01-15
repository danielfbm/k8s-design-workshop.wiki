By carefully reading the official [Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md) we can easily find a few important topics nested under [Kinds](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#types-kinds). The main goal of this page is to simplify the understanding of the document while attaching specific code snippets to exemplify how it is implemented with real-life examples.

In order to make it readable we will breakdown in the following parts:

- [Metadata](03-Metadata)
- [Spec](04-Spec)
- [Status](05-Status)
- [Others](06-Others)


## Recommended
Quick links to the official documents for the same:
- [Metadata](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#metadata)
- [Spec/Status](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#spec-and-status)
- [Typical status properties](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#typical-status-properties)
- [Related objects](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#references-to-related-objects)
- [Optional vs Required](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#optional-vs-required)

