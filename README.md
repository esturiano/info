# esturiano.ru — страница-заглушка

Публичная информационная страница с формой обратной связи. Хостинг — GitHub Pages,
домен `esturiano.ru` (CNAME).

## Что внутри

- `index.html` — вся страница: вёрстка, стили и логика формы в одном файле.
- `CNAME` — кастомный домен для GitHub Pages (`esturiano.ru`).
- `.nojekyll` — отключает обработку Jekyll (файлы отдаются как есть).

## Форма

Отправка идёт через [Web3Forms](https://web3forms.com): форма шлёт POST на
`https://api.web3forms.com/submit` с публичным `access_key`. Адрес получателя
(`esturiano@gmail.com`) в коде страницы **не хранится** — он привязан к ключу на
стороне Web3Forms, поэтому спам-ботам его взять неоткуда.

Тема письма формируется как `GitHub: <тема из формы>`.

Ключ задаётся в скрытом поле формы:

```html
<input type="hidden" name="access_key" value="...">
```

Если ключ нужно перевыпустить — получите новый на web3forms.com и замените значение.

## Локальный просмотр

Достаточно открыть `index.html` в браузере или поднять любой статический сервер:

```bash
python3 -m http.server 8000
```

## Публикация

GitHub Pages: ветка `main`, каталог `/` (root). Домен прописан в `CNAME`,
DNS-записи настраиваются у регистратора (`A` на IP GitHub Pages, `CNAME www` →
`esturiano.github.io`).
