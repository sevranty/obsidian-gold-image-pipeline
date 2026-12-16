# OGP Agent Entry Point

- Canonical architecture: `docs/architecture.md`.
- Canonical dependency order: `docs/dependency-map.md`.
- Canonical release gates: `docs/release-process.md`.
- OGP owns skill code, style contracts, validators, evals, assets, packages and releases in this repository.
- WebFactoryOS owns registry, routing, orchestration status and cross-project relations outside this repository.
- Do not copy WebFactoryOS registry data into OGP.
- Do not add runtime dependencies on WebFactoryOS.
- WebFactoryOS availability must not block OGP runtime, local validation or release candidate work.

## Архитектурный принцип вызова навыков

**Архитектурный принцип на будущее: короткий промпт, самодостаточный навык, никаких дублирующих инструкций.**

Промпт передаёт задачу, вход, необходимые переменные и вызов навыка. Постоянные алгоритм, стиль, формат, ограничения и проверка результата остаются у канонического навыка и его явно включённых компонентов. Не дублировать постоянные инструкции в промптах; исправлять источник, проверять минимальный вызов, выпускать изменения отдельно. Это относится к пользовательскому вызову, а не к необходимой генерации внутренних промптов или обязательным проверкам. Правило действует на будущие изменения и не требует переписывать существующие версии. [Общий принцип](https://github.com/sevranty/ai-skills#архитектурный-принцип-вызова-навыков) — ссылка для разработки, не runtime-зависимость.

## Technical checks and visual acceptance (OGP#47 / WFO#1354)

Follow the [WFO technical/visual acceptance rule](https://github.com/sevranty/web-factory-os/blob/main/docs/engineering/ci-acceleration-woodpecker-v1.md#technical-checks-and-visual-acceptance-wfo1354--wfo1355). Automated checks establish security, functionality, integrity and explicit technical contracts, not artistic quality. Inspect the actual visual result. Reuse existing image inspection for identical bytes and constraints; recheck changed inputs. Preserve required alpha, decoding, preservation and delivery contracts. No additional stage or mandatory aesthetic test.
