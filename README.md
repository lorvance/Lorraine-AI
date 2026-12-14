# Lorraine — экспериментальные языковые модели

Коллекция русскоязычных экспериментальных моделей Lorraine: версии весов, код архитектуры и консольные средства запуска.

## Модели

| Модель | Состав |
|---|---|
| **Hallucination 1M** | Base и Hallucium веса byte-level Transformer |
| **Hallucination 1.2** | Отдельный checkpoint ветки v2 (ранее называлась 1.1) |
| **Hallucination 2** | Чат-версия Hallucination 2 |
| **Molecular 1** | Base и chat checkpoints |
| **Molecular 1.1** | Экспериментальное дообучение Molecular 1 |
| **Molecular 2** | Чат-модель, около 5 млн параметров |
| **Molecular 2.1** | Те же веса Molecular 2 с обновлённым калькулятором; отдельного обучения весов 2.1 не было |
| **Molecular 2.2** | Чат-модель, около 10 млн параметров, и отдельный grounded candidate |
| **Elementary 1** | Base и chat checkpoints, модель для простых учебных тем |

Папки с исходными файлами лежат рядом с ZIP-архивами. В `MANIFEST-SHA256.txt` находятся контрольные суммы весов.

## Быстрый запуск

Нужен Python 3 и CPU-версия PyTorch. У каждой модели есть свой `requirements.txt`; зависимости устанавливаются из папки выбранной модели.

```bash
cd Lorraine-Molecular-2
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python chat.py --help
python chat.py --prompt "Что такое Linux?"
```

Пример для Hallucination 1M:

```bash
cd Lorraine-Hallucination-1M
python -m pip install -r requirements.txt
python chat.py --stage hallucium
```

Для Hallucination 1.2 этап указывается явно:

```bash
cd Lorraine-Hallucination-1.2
python -m pip install -r requirements.txt
python chat.py --stage hallucium-v2
```

Для остальных версий список аргументов отображается командой `python chat.py --help`. Описание режима grounding для Molecular 2.2 находится в `chat.py`.

Лицензия проекта: [MIT](LICENSE).
