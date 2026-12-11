# Hindu Temples of India: Open Dataset

A clean, hand-checked list of **57 of India's best-known Hindu temples across 18 states**, with the town, state, presiding deity and a one-line note on what each temple is known for.

Maintained by [World of Hindus](https://worldofhindus.com/), a free resource on Hindu festivals, temples, mantras and the history of Bharat.

**Browse it online:** https://ta-glich.github.io/hindu-temples-india/

## Files

| File | Format |
|---|---|
| [`data/temples.json`](data/temples.json) | JSON array |
| [`data/temples.csv`](data/temples.csv) | CSV, UTF-8, with a header row |

## Fields

| Field | Example |
|---|---|
| `name` | Kashi Vishwanath |
| `place` | Varanasi |
| `state` | Uttar Pradesh |
| `deity` | Shiva |
| `known` | Jyotirlinga in the holiest city of Kashi, on the Ganga |
| `url` | Link to a full visitor guide (timings, aarti, how to reach), where one exists |

## Use it

```js
const temples = await fetch(
  "https://raw.githubusercontent.com/ta-glich/hindu-temples-india/main/data/temples.json"
).then(r => r.json());

temples.filter(t => t.deity === "Shiva");
```

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/ta-glich/hindu-temples-india/main/data/temples.csv")
df.groupby("state").size()
```

## More from World of Hindus

- [12 Jyotirlinga guide](https://worldofhindus.com/temples/12-jyotirlinga/)
- [Temple guides](https://worldofhindus.com/temples/)
- [Today's Choghadiya](https://worldofhindus.com/choghadiya/) and a [free embeddable widget](https://worldofhindus.com/widget/)
- [History of Bharat series](https://worldofhindus.com/blog/history-of-bharat-part-1-the-beginning/)

## Corrections

Spotted a mistake or want a temple added? Open an issue or a pull request.

## License

Data: [CC BY 4.0](LICENSE). Please credit **World of Hindus (worldofhindus.com)**.
