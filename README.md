[![Verify Codebase](https://github.com/elemento-java/elemento/actions/workflows/verify.yml/badge.svg)](https://github.com/elemento-java/elemento/actions/workflows/verify.yml) [![Javadoc](https://img.shields.io/badge/JavaDoc-Online-green)](https://elemento-java.github.io/apidocs/) [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/elemento-java/elemento) [![Maven Central](https://img.shields.io/maven-central/v/org.jboss.elemento/elemento-core)](https://search.maven.org/search?q=g:org.jboss.elemento%20AND%20a:elemento-core) ![GWT3/J2CL compatible](https://img.shields.io/badge/GWT3/J2CL-compatible-brightgreen.svg)

# Elemento

Elemento simplifies working with [Elemental2](https://github.com/google/elemental2). In a nutshell, Elemento brings the following features to the table:

- Type safe [builders](https://elemento-java.github.io/builder-api.html), [event handlers](https://elemento-java.github.io/event-handlers.html) and [CSS selectors](https://elemento-java.github.io/selectors.html)
- [Helper methods](https://elemento-java.github.io/dom.html) to manipulate the DOM tree
- Simple, non-invasive, slash-based [router](https://elemento-java.github.io/router.html) with support for parameters and asynchronous loaders (`/a/:b/c`)
- Execute [asynchronous tasks](https://elemento-java.github.io/flow.html) in parallel, in sequence, or as long as a certain condition is met.
- Thin [logging](https://elemento-java.github.io/logger.html) wrapper around `console.log` using categories, log levels, and a predefined log format.
- Support of the [Intl](https://elemento-java.github.io/intl.html) JavaScript API
- Ready to be used with [GWT](https://www.gwtproject.org/) and [J2CL](https://github.com/google/j2cl)
- Minimal dependencies
    - [Elemental2](https://github.com/google/elemental2) (`elemental2-core`, `elemental2-dom` and `elemental2-webstorage`)
    - GWT ([`org.gwtproject.event:gwt-event`](https://github.com/gwtproject/gwt-event)
      and [`org.gwtproject.safehtml:gwt-safehtml`](https://github.com/gwtproject/gwt-safehtml))

# Get Help

If you need help, browse the documentation and API documentation, or file an issue.

- [Documentation](https://elemento-java.github.io/)
- [API documentation](https://elemento-java.github.io/apidocs/)
- [Issues](https://github.com/elemento-java/elemento/issues)

# Contributing

If you want to contribute to Elemento, please follow the steps in [contribution](CONTRIBUTING.md).
