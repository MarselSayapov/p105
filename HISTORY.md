# История сезона «Парк после дождя»

## Чек-лист индивидуальной отработки

Участник — @MarselSayapov. Две серии подготовлены в отдельных ветках. Отметки отражают выполненные Git-действия, ссылки для зачёта приводятся в issue курса.

- [x] Атомарные коммиты сцен: [`0c87281`](https://github.com/MarselSayapov/p105/commit/0c87281c482bf87a474e1d7306a12d777f45f1fc) и [`9a300f4`](https://github.com/MarselSayapov/p105/commit/9a300f40bb0521d31d28f2a41210c0e5c915076c).
- [x] Конфликты в `canon.md` и `index.md` разрешены в [`9a300f4`](https://github.com/MarselSayapov/p105/commit/9a300f40bb0521d31d28f2a41210c0e5c915076c). Сохранены стойка с лентой, записка Наташи и обе строки оглавления.
- [x] Найдена несогласованность S2 в [`9a300f4`](https://github.com/MarselSayapov/p105/commit/9a300f40bb0521d31d28f2a41210c0e5c915076c). Во второй серии Пьер убирает каменный столб, а Ржевский позже на него опирается.
- [x] Git bisect: `good=0257109`, `bad=dc2c219`, первый сломавший коммит — [`9a300f4`](https://github.com/MarselSayapov/p105/commit/9a300f40bb0521d31d28f2a41210c0e5c915076c).
- [x] Исправление [`a9819b1`](https://github.com/MarselSayapov/p105/commit/a9819b10605ace16fa7ed50cc210d4d61fb1fc82). Пьер убирает деревянную стойку, каменный столб остаётся у скамейки.
- [x] Rebase второй сцены на [`96a27e0`](https://github.com/MarselSayapov/p105/commit/96a27e00c312b0458638964edfebc29c7bb8acaf): [`34bda67`](https://github.com/MarselSayapov/p105/commit/34bda67ac414be90a540de686a026bfcb1de50eb) → [`9a300f4`](https://github.com/MarselSayapov/p105/commit/9a300f40bb0521d31d28f2a41210c0e5c915076c). Сценарий S2 проверен на новой базе и найдено противоречие.
- [ ] PR и review в формате практики. Для индивидуальной отработки приложено [ИИ-ревью](REVIEW.md), замечания учтены в [`9441dfa`](https://github.com/MarselSayapov/p105/commit/9441dfa64959ae877da25d0bc35bfb4238e8ccce).
- [x] Backport: `git cherry-pick -x` перенёс [`d0d5423`](https://github.com/MarselSayapov/p105/commit/d0d5423d8f5a3dd8b5081cfde62618cce552c82e) в [`97e64ec`](https://github.com/MarselSayapov/p105/commit/97e64ecd3a40c450c4286cc0828a21546ece3510). Интеграция в `release/v0.3` — [`ca1933f`](https://github.com/MarselSayapov/p105/commit/ca1933f5fbef0c439f895049199cd666fe083d43).
- [x] Тег `v0.4` и [заметки к релизу](release-notes.md).
- [x] TBD. Короткая ветка `scene/01` добавила одну серию и была сразу интегрирована в `main` в [`96a27e0`](https://github.com/MarselSayapov/p105/commit/96a27e00c312b0458638964edfebc29c7bb8acaf).
- [x] GitFlow. Уточнение для выпущенного сезона перенесено отдельной веткой `backport/park-props` в `release/v0.3`.

## Проверка после исправления

| Сценарий | Результат |
| --- | --- |
| S1 | Записка назначает встречу у каменного столба, туда же приходит Ржевский. |
| S2 | Пьер убирает деревянную стойку. Каменный столб остаётся у скамейки. |
| S3 | Наташа оставляет ленту после полудня, встреча происходит вечером. |
| S4 | Архив v0.3 и новый сезон сходятся в описании столба. В ветку `release/v0.3` перенесено уточнение только файла архива, детали старого выпуска сохранены. |

## Рефлексия

В конфликтах Git было видно, где обе сцены обновили канон и оглавление. После rebase потребовалось прочитать обе сцены целиком, чтобы заметить, что во второй исчезает предмет, нужный в её финале. Исправление меняет действие Пьера и уточняет реквизит. Уточнение для старого сезона выделено в отдельный коммит, поэтому backport переносит только нужный абзац.

## Схема истории

Ветки названы через дефис для схемы. `scene-02-before` сохраняет старый хеш второй сцены.

```mermaid
gitGraph TB:
  commit id: "7152014" tag: "v0.3"
  branch release-v0.3
  checkout main
  commit id: "7d12e1a шаблон"
  branch canon-v1
  commit id: "0257109"
  checkout main
  merge canon-v1 id: "11c7397"
  branch scene-02-before
  commit id: "34bda67"
  checkout main
  branch scene-01
  commit id: "0c87281"
  checkout main
  merge scene-01 id: "96a27e0"
  branch scene-02
  commit id: "9a300f4" type: REVERSE
  checkout main
  merge scene-02 id: "dc2c219"
  branch fix-park-props
  commit id: "d0d5423"
  commit id: "a9819b1"
  checkout main
  merge fix-park-props id: "43b35a2"
  commit id: "9441dfa"
  commit id: "История и заметки" tag: "v0.4"
  checkout release-v0.3
  branch backport-park-props
  commit id: "97e64ec"
  checkout release-v0.3
  merge backport-park-props id: "ca1933f"
```
