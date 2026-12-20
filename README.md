# awesome-i18n

Internationalization resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [unicode-org.github.io/icu](https://unicode-org.github.io/icu/)
- [cldr.unicode.org](https://cldr.unicode.org/)
- [formatjs.github.io](https://formatjs.github.io/)
- [www.i18next.com](https://www.i18next.com/)

## Practical comparison

Format zero, one, two and five items in English and Polish. Add an Arabic locale and test reading direction.

Compare message-level plural rules with concatenated fragments.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
