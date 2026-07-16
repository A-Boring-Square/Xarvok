# Tenses Apects and Questions

## Tense System

Xarvok uses a default present tense. At the beginning of a sentence, the tense is assumed to be present unless another tense marker is provided.

The marker `prx` is used only when explicitly returning the sentence to the present tense after a previous temporal context.

| Tense | Marker |
| ----- | ------ |
| Present | Default (`prx` to reset) |
| Past | `pux` |
| Future | `fut` |
| Recent / Near Past | `nu-pux` |
| Distant Past | `fu-pux` |
| Near Future | `nu-fut` |
| Distant Future | `fu-fut` |

### Temporal Prefixes

The prefixes [`nu-`](./PrefixesAndSufixes.md#TemporalPrefixes) (near) and [`fu-`](./PrefixesAndSufixes.md##TemporalPrefixes) (far) modify the distance of an event in time.

- `nu-` indicates that an event is close to the reference time.
- `fu-` indicates that an event is far from the reference time.

## Aspect System

Xharvok uses aspect markers to describe the state or completion of an action.

Aspect markers are applied from left to right and persist until replaced by another aspect marker.

| Aspect | Marker |
| ------ | ------ |
| Continuous | `rx-*` |
| Completed | `fnx-*` |
| Habitual | `ebx-*` |
| Hypothetical | `epx-*` |

Aspect markers modify the tense marker that follows them.

## Questions

Questions are marked by placing `kex` at the beginning of a sentence.

Any state marker, including tense and aspect markers, may follow immediately after `kex`.
