## Table of contents

- [**Introduction**]()
  - [What is ha-store]()
  - [The competition]()
- [**Concepts**]()
  - [Coalescing]()
  - [Batching]()
  - [Retrying]()
  - [Circuit-breaking]()
  - [Micro-caching]()
- [**The formulas**]()
  - [Calculating the Zeta distribution]()
  - [Optimizing your ha-store settings]()
- [**Samples**](#samples)
  - [Express+Mongo](#express+mongo)
- [**References**]()
  - [Micro-caching white paper]()


---

## Samples

### Express+mongo

Includes all of the ha-store features (retry, circuit-breaker, batching, coalescing, caching) in this very classical Express+Mongo application

[Gist](https://gist.github.com/fed135/01fc38761b0ebc5b28194c5632fa914f)
