## **Гайд по использованию неофициального api MangaLib**

#### (Актуально на 02.01.2026)

Основа большинства запросов - slug (slug_url). Это уникальный идентификатор каждого тайтла,
он состоит из 2х частей: id и slug, соединенных двумя дефисами. Пример: 7965--chainsaw-man, где 7965 - id, а
chainsaw-man - slug.

1. Базовый url api - https://api.cdnlibs.org/api. При запросе возвращает список последних коллекций и отзывов<br>

```python
response = httpx.get('https://api.cdnlibs.org/api')
```

[(пример полного ответа)](./responses/latest_collections.json)

2. Получение списка серверов с изображениями. Можно использовать для получения изображений каждой странички при помощи
   относительной ссылки, полученной из ответа в пункте 8.

```python
response = httpx.get('https://api.cdnlibs.org/api/constants?fields[]=imageServers')
```

[(пример полного ответа)](./responses/image_servers.json)

3. Поиск тайтла по названию (параметр site_id обязателен):<br>

```python
from urllib.parse import quote

search_query = quote("Человек бензопила")
response = httpx.get(f'https://api.cdnlibs.org/api/manga?q={search_query}&site_id[]=1')
```

[(пример полного ответа)](./responses/search_results.json)<br> Ответ будет содержать список тайтлов, похожих на ваш
запрос. Из ответа можно получить
информацию об определенном тайтле, например:

```json
{
  "id": 7965,
  "name": "Chainsaw Man",
  "rus_name": "Человек-бензопила",
  "eng_name": "Chainsaw Man",
  "model": "manga",
  "slug": "chainsaw-man",
  "slug_url": "7965--chainsaw-man",
  "cover": {
    "filename": "fccd5195-73a5-4047-bed2-54040da29715",
    "thumbnail": "https://cover.imglib.info/uploads/cover/chainsaw-man/cover/fccd5195-73a5-4047-bed2-54040da29715_thumb.jpg",
    "default": "https://cover.imglib.info/uploads/cover/chainsaw-man/cover/fccd5195-73a5-4047-bed2-54040da29715.jpg",
    "md": "https://cover.imglib.info/uploads/cover/chainsaw-man/cover/fccd5195-73a5-4047-bed2-54040da29715.jpg"
  },
  "ageRestriction": {
    "id": 4,
    "label": "18+"
  },
  "site": 1,
  "type": {
    "id": 1,
    "label": "Манга"
  },
  "rating": {
    "average": "9.44",
    "averageFormated": "9.4",
    "votes": 89177,
    "votesFormated": "89.2 K",
    "user": 0
  },
  "is_licensed": false,
  "content_marking": [],
  "status": {
    "id": 2,
    "label": "Завершён"
  },
  "releaseDateString": "2018 г."
}
```

Из ответа ясно, что тайтл имеет id ```7965``` , slug ```chainsaw-man``` и slug_url ```7965--chainsaw-man```.
Именно последний нам и нужен для всех остальных запросов.

4. Поиск похожих тайтлов (это такие тайтлы, которые сами пользователи определили похожими на данный)<br>

```python
response = httpx.get('https://api.cdnlibs.org/api/manga/7965--chainsaw-man/relations')
```

[(пример полного ответа)](./responses/similar_manga.json)

5. Поиск связанных тайтлов<br>

```python
response = httpx.get('https://api.cdnlibs.org/api/manga/7965--chainsaw-man/relations')
```

[(пример полного ответа)](./responses/related_manga.json)

6. Просмотр статистики тайтла. Есть параметры bookmarks и rating<br>

```python
response = httpx.get('https://api.cdnlibs.org/api/manga/7965--chainsaw-man/stats?bookmarks=true&rating=true')
```

[(пример полного ответа)](./responses/manga_stats.json)

7. Просмотр списка глав тайтла<br>

```python
response = httpx.get('https://api.cdnlibs.org/api/manga/7965--chainsaw-man/chapters')
```

[(пример полного ответа)](./responses/chapters_list.json)

8. Просмотр информации о главе (для получения данных нужны branch_id - id команды переводчика, можно получить из пункта
   6, number - номер главы, volume - номер тома)<br>

```python
response = httpx.get('https://api.cdnlibs.org/api/manga/7965--chainsaw-man/chapter?branch_id=4667&number=20&volume=3')
```

[(пример полного ответа)](./responses/chapter_details.json)

9. Просмотр списка комментариев под определенной страницей определенной главы тайтла<br>

```python
response = httpx.get(
    'https://api.cdnlibs.org/api/comments?page=1&post_id=275904&post_page=4&post_type=chapter&sort_by=id&sort_type=desc')
```

[(пример полного ответа)](./responses/comments.json)

10. Просмотр главных персонажей тайтла. Для получения данных нужен id (из пункта 3)<br>

```python
response = httpx.get('https://api.cdnlibs.org/api/character?limit=0&media_id=7965&media_type=manga&position=Main')
```

[(пример полного ответа)](./responses/characters.json)<br>

11. Также есть несколько эндпоинтов, которые при запросе выдают 302:
    ```https://api.cdnlibs.org/api/auth/me```, ```https://api.cdnlibs.org/api/manga/7965--chainsaw-man/bookmark```,
    ```https://api.cdnlibs.org/api/notifications/count```
