# Отчет по интеграционному тестированию API

В данном документе зафиксированы результаты тестирования поискового API (v1.0.0). 

Наш API построен на базе фреймворка **FastAPI**, который автоматически генерирует интерактивную документацию OpenAPI (Swagger UI).

**Общий вид страницы Swagger UI с раскрытым списком эндпоинтов**
![alt](https://github.com/user-attachments/assets/170c5210-4ff1-482f-8b9b-12b2bbd838a9)

**Раскрытый эндпоинт /api/pages/sale (пример)**
![alt](https://github.com/user-attachments/assets/5a0c0b71-1ae4-4240-ad33-d0b6c5a37106)


---

## 1. Страница «Новинки» (`/api/pages/new`)

**Цель:** Проверить, что товары ранжируются по свежести/редкости (`novelty`), а товары с одинаковым баллом новизны корректно разрешаются тай-брейкером `final_score`.

* **Запрос:** `GET /api/pages/new?limit=10&sort=novelty&order=desc&in_stock=true`

### Топ-5 выдачи

| Ранг | ID | Название | Novelty | Final Score | Популярность | Причина позиции (Tie-breaker) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 7160 | PEACEMAKER Мужская Куртка Combat Liner | 11.04 | 4.14 | 17.50 | Лидер по final_score среди новинок |
| 2 | 8605 | ROA Мужской Свитер Fai Half Zip | 11.04 | 3.79 | 23.73 | 2-е место по final_score |
| 3 | 7716 | B.EAUTIFUL Кепка B.e | 11.04 | 3.67 | 12.34 | 3-е место по final_score (со скидкой 20%) |
| 4 | 7901 | CARHARTT WIP Мужская Куртка Og Active | 11.04 | 3.39 | 16.63 | 4-е место по final_score |
| 5 | 6887 | WASTED PARIS Шарф Bury | 11.04 | 3.19 | 8.50 | 5-е место по final_score (со скидкой 50%) |

<details>
<summary><b>📄 Показать полный JSON-ответ</b></summary>

```json
{
  "query_params": {
    "limit": 10,
    "sort": [
      "novelty:desc",
      "final_score:desc"
    ],
    "filter": [
      "in_stock = true"
    ]
  },
  "hits": [
    {
      "id": "7160",
      "title": "PEACEMAKER Мужская Куртка Combat Liner",
      "category_id": "29652357",
      "category_name": "СКИДКИ",
      "category_parent": "Каталог",
      "brand": "PEACEMAKER",
      "gender": "Унисекс",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/3521/2509811137/AW-25_PEACEMAKER_PCM2OJ01ANY00199_BLACK_0.jpg",
      "price": 14995,
      "old_price": 29990,
      "in_stock": true,
      "sizes": [
        "L"
      ],
      "variant_ids": [
        "2700010149239"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-layner-combat-liner-2?variant_id=1908607649"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 17.5,
      "novelty": 11.04,
      "final_score": 4.14
    },
    {
      "id": "8605",
      "title": "ROA Мужской Свитер Fai Half Zip",
      "category_id": "30647854",
      "category_name": "Under 50000",
      "category_parent": "Каталог",
      "brand": "ROA",
      "gender": "Муж",
      "color": "WASHED BLACK",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/1369/2910725465/SS-26_ROA_YBMW038FA35_WASHED-BLACK_0.jpg",
      "price": 22990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "M",
        "L",
        "XL"
      ],
      "variant_ids": [
        "2700010492991",
        "2700010493004",
        "2700010493011"
      ],
      "urls": [
        "https://kixbox.ru/product/sviter-vyazanyy-half-zip-fai-half-zip-sweater?variant_id=2104256993",
        "https://kixbox.ru/product/sviter-vyazanyy-half-zip-fai-half-zip-sweater?variant_id=2104257073",
        "https://kixbox.ru/product/sviter-vyazanyy-half-zip-fai-half-zip-sweater?variant_id=2104257033"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 23.73,
      "novelty": 11.04,
      "final_score": 3.7933
    },
    {
      "id": "7716",
      "title": "B.EAUTIFUL Кепка B.e",
      "category_id": "29923604",
      "category_name": "Мужское sale",
      "category_parent": "Каталог",
      "brand": "B.EAUTIFUL",
      "gender": "Унисекс",
      "color": "BLUE PLAID / WHITE",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/5169/2554598449/AW-25_B.EAUTIFUL_C013-HT-005_BLUE-PLAID---WHITE_0.jpg",
      "price": 6392,
      "old_price": 7990,
      "in_stock": true,
      "sizes": [
        "ONE SIZE"
      ],
      "variant_ids": [
        "2700010166236"
      ],
      "urls": [
        "https://kixbox.ru/product/kepka-be-hat"
      ],
      "discount": 20,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 12.34,
      "novelty": 11.04,
      "final_score": 3.6765
    },
    {
      "id": "7901",
      "title": "CARHARTT WIP Мужская Куртка 50 Years Anniversary Og Active Jacket",
      "category_id": "29644971",
      "category_name": "Мужское",
      "category_parent": "Каталог",
      "brand": "Carhartt WIP",
      "gender": "Муж",
      "color": "BLUE / USA RED (STONE BLEACHED)",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/1153/2592302209/AW-25_CARHARTT-WIP_I035966_BLUE---USA-RED-_STONE-BLEACHED__0.jpg",
      "price": 64990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "S",
        "XL",
        "L",
        "XXL"
      ],
      "variant_ids": [
        "2700010077785",
        "2700010077815",
        "2700010077808",
        "2700010077822"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-dzhinsovaya-s-kapyushonom-50-years-anniversary-og-active-jacket-denim?variant_id=1953365033",
        "https://kixbox.ru/product/kurtka-dzhinsovaya-s-kapyushonom-50-years-anniversary-og-active-jacket-denim?variant_id=1953365073",
        "https://kixbox.ru/product/kurtka-dzhinsovaya-s-kapyushonom-50-years-anniversary-og-active-jacket-denim?variant_id=1953365057",
        "https://kixbox.ru/product/kurtka-dzhinsovaya-s-kapyushonom-50-years-anniversary-og-active-jacket-denim?variant_id=1967483985"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 16.63,
      "novelty": 11.04,
      "final_score": 3.3933
    },
    {
      "id": "6887",
      "title": "WASTED PARIS Шарф Bury",
      "category_id": "29652089",
      "category_name": "Аксессуары",
      "category_parent": "Женское",
      "brand": "WASTED PARIS",
      "gender": "Унисекс",
      "color": "BLACK/WHITE",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/3921/2450722641/AW-25_WASTED-PARIS_BURY_SCARF_BLACK-WHITE_0.jpg",
      "price": 3245,
      "old_price": 6490,
      "in_stock": true,
      "sizes": [
        "ONE SIZE"
      ],
      "variant_ids": [
        "2700010033620"
      ],
      "urls": [
        "https://kixbox.ru/product/sharf-bury-scarf"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 8.5,
      "novelty": 11.04,
      "final_score": 3.1946
    },
    {
      "id": "8074",
      "title": "MAHARISHI Мужская Футболка Waffle Kimono",
      "category_id": "29924323",
      "category_name": "Мужские футболки SALE",
      "category_parent": "Каталог",
      "brand": "MAHARISHI",
      "gender": "Муж",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/5689/2667738681/AW-25_MAHARISHI_7127_BLACK_0.jpg",
      "price": 9495,
      "old_price": 18990,
      "in_stock": true,
      "sizes": [
        "XL"
      ],
      "variant_ids": [
        "2700010145545"
      ],
      "urls": [
        "https://kixbox.ru/product/futbolka-kor-rukav-waffle-kimono-tee?variant_id=1984407105"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 8.5,
      "novelty": 11.04,
      "final_score": 3.1946
    },
    {
      "id": "8127",
      "title": "HUF Носки Fuck It Marled Sock",
      "category_id": "29923604",
      "category_name": "Мужское sale",
      "category_parent": "Каталог",
      "brand": "HUF",
      "gender": "Унисекс",
      "color": "OLIVE",
      "season": "HO-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/3129/2626047033/HO-25_HUF_SK00870-OLIVE_OLIVE_0.jpg",
      "price": 1194,
      "old_price": 1990,
      "in_stock": true,
      "sizes": [
        "ONE SIZE"
      ],
      "variant_ids": [
        "2700010129309"
      ],
      "urls": [
        "https://kixbox.ru/product/noski-fuck-it-marled-sock"
      ],
      "discount": 40,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 8.4,
      "novelty": 11.04,
      "final_score": 3.1794
    },
    {
      "id": "5409",
      "title": "OBEY Мужская Куртка Tilton Work",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Obey",
      "gender": "Муж",
      "color": "SILVER GREY FADED WASH",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/470/1011728854/SS-25_OBEY_121800588_SILVER-GREY-FADED-WASH_0.jpg",
      "price": 12495,
      "old_price": 24990,
      "in_stock": true,
      "sizes": [
        "XL",
        "S"
      ],
      "variant_ids": [
        "2700009449203",
        "2700009449173"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-tilton-work-jacket?variant_id=823027027",
        "https://kixbox.ru/product/kurtka-tilton-work-jacket?variant_id=823027014"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 8.33,
      "novelty": 11.04,
      "final_score": 3.1694
    },
    {
      "id": "7798",
      "title": "FRED PERRY Мужская Рубашка Zip Through",
      "category_id": "29652033",
      "category_name": "Рубашки",
      "category_parent": "Одежда",
      "brand": "Fred Perry",
      "gender": "Муж",
      "color": "36A",
      "season": "HO-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/4257/2592968865/HO-25_FRED-PERRY_M5684_36A_0.jpg",
      "price": 18392,
      "old_price": 22990,
      "in_stock": true,
      "sizes": [
        "S",
        "L",
        "M",
        "XXL",
        "XL"
      ],
      "variant_ids": [
        "2700010120849",
        "2700010120863",
        "2700010120856",
        "2700010120887",
        "2700010120870"
      ],
      "urls": [
        "https://kixbox.ru/product/rubashka-dl-rukav-zip-through-overshirt-567d53?variant_id=1945962169",
        "https://kixbox.ru/product/rubashka-dl-rukav-zip-through-overshirt-567d53?variant_id=1945962097",
        "https://kixbox.ru/product/rubashka-dl-rukav-zip-through-overshirt-567d53?variant_id=1945962161",
        "https://kixbox.ru/product/rubashka-dl-rukav-zip-through-overshirt-567d53?variant_id=1945962121",
        "https://kixbox.ru/product/rubashka-dl-rukav-zip-through-overshirt-567d53?variant_id=1945962145"
      ],
      "discount": 20,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 8.29,
      "novelty": 11.04,
      "final_score": 3.1624
    },
    {
      "id": "7726",
      "title": "THE HUNDREDS Мужская Футболка Chaos Model",
      "category_id": "30647832",
      "category_name": "Under 5000",
      "category_parent": "Каталог",
      "brand": "The Hundreds",
      "gender": "Муж",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/5449/2554606921/AW-25_THE-HUNDREDS_T25F201008_BLACK_0.jpg",
      "price": 3495,
      "old_price": 6990,
      "in_stock": true,
      "sizes": [
        "XL"
      ],
      "variant_ids": [
        "2700010073428"
      ],
      "urls": [
        "https://kixbox.ru/product/futbolka-kor-rukav-chaos-model-t-shirt?variant_id=1943511153"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 7.66,
      "novelty": 11.04,
      "final_score": 3.0628
    }
  ]
}
```
</details>

**Аналитический вывод**: Весь Топ выдачи состоит из товаров с максимальным и идентичным баллом новизны (11.04, то есть 0 покупок). Вместо случайной выдачи алгоритм применил вторичную сортировку по final_score:desc, выстроив "новинки" по убыванию их потенциальной коммерческой привлекательности.

---

## 2. Страница «Распродажа» (`/api/pages/sale`)

**Цель:** Убедиться, что первичная сортировка по размеру скидки работает жестко, а внутри одинаковых скидок товары выстраиваются по коммерческой ценности.

* **Запрос:** `GET /api/pages/sale?limit=10&sort=discount&order=desc&is_sale=true&in_stock=true`

### Топ-5 выдачи

| Ранг | ID | Название | Скидка (%) | Final Score | Популярность | Примечание |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 7507 | PLEASURES Шапка Arch Beanie | 50% | 5.7198 | 192.26 | Абсолютный хит (Макс. популярность) |
| 2 | 7118 | GRAMICCI Носки Tie Dye Crew | 50% | 5.2843 | 59.05 | Высокая популярность + Скидка |
| 3 | 7492 | PLEASURES Мужская Толстовка Despair | 50% | 4.7247 | 76.34 | Высокая популярность + Скидка |
| 4 | 7056 | OBEY Мужская Рубашка Laurel Woven | 50% | 4.7094 | 37.46 | Средняя популярность |
| 5 | 7103 | GRAMICCI Мужская Толстовка Original Freedom... | 50% | 4.5832 | 42.45 | Средняя популярность |

<details>
<summary><b>📄 Показать полный JSON-ответ</b></summary>

```json
{
  "query_params": {
    "limit": 10,
    "sort": [
      "discount:desc",
      "final_score:desc"
    ],
    "filter": [
      "in_stock = true AND is_sale = true"
    ]
  },
  "hits": [
    {
      "id": "7507",
      "title": "PLEASURES Шапка Arch Beanie",
      "category_id": "30647826",
      "category_name": "Under 3000",
      "category_parent": "Каталог",
      "brand": "Pleasures",
      "gender": "Унисекс",
      "color": "GREY",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/3145/2534452297/AW-25_PLEASURES_P25F094-GREY_GREY_0.jpg",
      "price": 2995,
      "old_price": 5990,
      "in_stock": true,
      "sizes": [
        "ONE SIZE"
      ],
      "variant_ids": [
        "2700010167431"
      ],
      "urls": [
        "https://kixbox.ru/product/shapka-arch-beanie"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 192.26,
      "novelty": 8.45,
      "final_score": 5.7198
    },
    {
      "id": "7118",
      "title": "GRAMICCI Носки Tie Dye Crew",
      "category_id": "30647826",
      "category_name": "Under 3000",
      "category_parent": "Каталог",
      "brand": "GRAMICCI",
      "gender": "Унисекс",
      "color": "PURPLE",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/4489/2458505609/AW-25_GRAMICCI_SX-M36_PURPLE_0.jpg",
      "price": 1745,
      "old_price": 3490,
      "in_stock": true,
      "sizes": [
        "25-27CM"
      ],
      "variant_ids": [
        "2700010142247"
      ],
      "urls": [
        "https://kixbox.ru/product/noski-tie-dye-crew-socks-3e7b85"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 59.05,
      "novelty": 10.04,
      "final_score": 5.2843
    },
    {
      "id": "7492",
      "title": "PLEASURES Мужская Толстовка Despair",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Pleasures",
      "gender": "Муж",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/8073/2581528457/AW-25_PLEASURES_P25F022-BLACK_BLACK_0.jpg",
      "price": 11495,
      "old_price": 22990,
      "in_stock": true,
      "sizes": [
        "L",
        "M",
        "XL"
      ],
      "variant_ids": [
        "2700010149727",
        "2700010149710",
        "2700010149734"
      ],
      "urls": [
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-despair-hoodie?variant_id=1932282881",
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-despair-hoodie?variant_id=1932282857",
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-despair-hoodie?variant_id=1932282849"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 76.34,
      "novelty": 8.45,
      "final_score": 4.7247
    },
    {
      "id": "7056",
      "title": "OBEY Мужская Рубашка Laurel Woven",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Obey",
      "gender": "Муж",
      "color": "MOSS GREEN MULTI",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/4105/2498547721/AW-25_OBEY_181200419_MOSS-GREEN-MULTI_0.jpg",
      "price": 7995,
      "old_price": 15990,
      "in_stock": true,
      "sizes": [
        "S",
        "XL",
        "XXL"
      ],
      "variant_ids": [
        "2700009831213",
        "2700009831244",
        "2700009831251"
      ],
      "urls": [
        "https://kixbox.ru/product/rubashka-dl-rukav-laurel-woven-2?variant_id=1901667177",
        "https://kixbox.ru/product/rubashka-dl-rukav-laurel-woven-2?variant_id=1901667137",
        "https://kixbox.ru/product/rubashka-dl-rukav-laurel-woven-2?variant_id=1901667185"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 37.46,
      "novelty": 10.04,
      "final_score": 4.7094
    },
    {
      "id": "7103",
      "title": "GRAMICCI Мужская Толстовка Original Freedom Zip",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "GRAMICCI",
      "gender": "Муж",
      "color": "BURNT ORANGE",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/4809/2498540233/AW-25_GRAMICCI_G5FU-J094_BURNT-ORANGE_0.jpg",
      "price": 8995,
      "old_price": 17990,
      "in_stock": true,
      "sizes": [
        "M"
      ],
      "variant_ids": [
        "2700010141677"
      ],
      "urls": [
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-na-molnii-original-freedom-zip-hooded-sweatshirt?variant_id=1901672321"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 42.45,
      "novelty": 9.45,
      "final_score": 4.5832
    },
    {
      "id": "7278",
      "title": "FRED PERRY Мужской Кардиган Textured Zip Through",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Fred Perry",
      "gender": "Муж",
      "color": "560",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/2361/2569627961/AW-25_FRED-PERRY_K1304_560_0.jpg",
      "price": 12495,
      "old_price": 24990,
      "in_stock": true,
      "sizes": [
        "M",
        "L",
        "S",
        "XL"
      ],
      "variant_ids": [
        "2700009974897",
        "2700009974903",
        "2700009974880",
        "2700009974910"
      ],
      "urls": [
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1928945065",
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1928945057",
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1932281913",
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1932281921"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 38.14,
      "novelty": 9.04,
      "final_score": 4.2605
    },
    {
      "id": "6024",
      "title": "PLEASURES Мужская Футболка Psycho Heavyweight",
      "category_id": "29651913",
      "category_name": "Одежда",
      "category_parent": "Мужское",
      "brand": "Pleasures",
      "gender": "Муж",
      "color": "MULTI",
      "season": "SU-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/7425/2035645697/SU-25_PLEASURES_P25SU020-MULTI_MULTI_0.jpg",
      "price": 5495,
      "old_price": 10990,
      "in_stock": true,
      "sizes": [
        "L",
        "M"
      ],
      "variant_ids": [
        "2700009720302",
        "2700009720296"
      ],
      "urls": [
        "https://kixbox.ru/product/futbolka-kor-rukav-psycho-heavyweight-shirt?variant_id=1072733185",
        "https://kixbox.ru/product/futbolka-kor-rukav-psycho-heavyweight-shirt?variant_id=1072733825"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 36.92,
      "novelty": 9.04,
      "final_score": 4.2238
    },
    {
      "id": "7160",
      "title": "PEACEMAKER Мужская Куртка Combat Liner",
      "category_id": "29652357",
      "category_name": "СКИДКИ",
      "category_parent": "Каталог",
      "brand": "PEACEMAKER",
      "gender": "Унисекс",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/3521/2509811137/AW-25_PEACEMAKER_PCM2OJ01ANY00199_BLACK_0.jpg",
      "price": 14995,
      "old_price": 29990,
      "in_stock": true,
      "sizes": [
        "L"
      ],
      "variant_ids": [
        "2700010149239"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-layner-combat-liner-2?variant_id=1908607649"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 17.5,
      "novelty": 11.04,
      "final_score": 4.14
    },
    {
      "id": "789",
      "title": "ROA Ботинки Katharina",
      "category_id": "50207393",
      "category_name": "ROA",
      "category_parent": "Бренды",
      "brand": "ROA",
      "gender": "Муж",
      "color": "BLACK",
      "season": "SS-23",
      "image_url": "https://static.insales-cdn.com/images/products/1/7995/855744315/SS-23_ROA_KFA10-001_BLACK_0.jpg",
      "price": 24995,
      "old_price": 49990,
      "in_stock": true,
      "sizes": [
        "37",
        "39",
        "41",
        "38"
      ],
      "variant_ids": [
        "2700010152789",
        "2700010152802",
        "2700010152826",
        "2700010152796"
      ],
      "urls": [
        "https://kixbox.ru/product/botinki-nizkie-iz-tekstilyakozhi-katharina-3?variant_id=1908607297",
        "https://kixbox.ru/product/botinki-nizkie-iz-tekstilyakozhi-katharina-3?variant_id=1908607273",
        "https://kixbox.ru/product/botinki-nizkie-iz-tekstilyakozhi-katharina-3?variant_id=1908607241",
        "https://kixbox.ru/product/botinki-nizkie-iz-tekstilyakozhi-katharina-3?variant_id=1908607225"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 48.29,
      "novelty": 8.04,
      "final_score": 4.0271
    },
    {
      "id": "5480",
      "title": "OBEY Женские Шорты Shift Panel",
      "category_id": "29923679",
      "category_name": "Obey SALE",
      "category_parent": "Каталог",
      "brand": "Obey",
      "gender": "Жен",
      "color": "DIGITAL BLACK FADED WASH",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/1855/1016293183/SS-25_OBEY_272100058_DIGITAL-BLACK-FADED-WASH_0.jpg",
      "price": 7495,
      "old_price": 14990,
      "in_stock": true,
      "sizes": [
        "24"
      ],
      "variant_ids": [
        "2700009480756"
      ],
      "urls": [
        "https://kixbox.ru/product/shorty-shift-panel-short?variant_id=824532859"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 14.76,
      "novelty": 10.04,
      "final_score": 3.5583
    }
  ]
}
```
</details>

**Аналитический вывод**: Первичная сортировка выполнена успешно — в топ выведены только товары с максимальной скидкой по каталогу (50%). Вторичная сортировка (тай-брейкер) внутри группы "-50%" идеально отранжировала товары: на первом месте находится товар с popularity = 192.26, а далее значения закономерно убывают.

---

## 3. Базовая фильтрация: «Мужское» (`/api/pages/mens`)

**Цель:** Проверить изоляцию выдачи по текстовому фильтру (строгое соответствие `gender = 'Муж'`) при стандартной сортировке по `final_score`.

* **Запрос:** `GET /api/pages/mens?limit=10&sort=final_score&order=desc&in_stock=true&gender=Муж`

### Топ-5 выдачи

| Ранг | ID | Название | Пол | Final Score | Популярность |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 8198 | PLEASURES Мужской Лонгслив Incognito | Муж | 5.7727 | 300.19 |
| 2 | 8788 | RIPNDIP Мужская Футболка Wasteland | Муж | 4.9714 | 134.56 |
| 3 | 7492 | PLEASURES Мужская Толстовка Despair | Муж | 4.7247 | 76.34 |
| 4 | 7056 | OBEY Мужская Рубашка Laurel Woven | Муж | 4.7094 | 37.46 |
| 5 | 7228 | CARHARTT WIP Мужские Брюки Cole Cargo | Муж | 4.6908 | 46.48 |

<details>
<summary><b>📄 Показать полный JSON-ответ</b></summary>

```json
{
  "query_params": {
    "limit": 10,
    "sort": [
      "final_score:desc"
    ],
    "filter": [
      "in_stock = true AND gender = 'Муж'"
    ]
  },
  "hits": [
    {
      "id": "8198",
      "title": "PLEASURES Мужской Лонгслив Incognito",
      "category_id": "29652357",
      "category_name": "СКИДКИ",
      "category_parent": "Каталог",
      "brand": "Pleasures",
      "gender": "Муж",
      "color": "BLACK",
      "season": "HO-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/1353/2718442825/HO-25_PLEASURES_P25W066-BLACK_BLACK_0.jpg",
      "price": 5592,
      "old_price": 6990,
      "in_stock": true,
      "sizes": [
        "M",
        "XL",
        "L",
        "XXL"
      ],
      "variant_ids": [
        "2700010483500",
        "2700010483524",
        "2700010483517",
        "2700010483531"
      ],
      "urls": [
        "https://kixbox.ru/product/dzhemper-incognito-long-sleeve?variant_id=2024586593",
        "https://kixbox.ru/product/dzhemper-incognito-long-sleeve?variant_id=2024586585",
        "https://kixbox.ru/product/dzhemper-incognito-long-sleeve?variant_id=2024586625",
        "https://kixbox.ru/product/dzhemper-incognito-long-sleeve?variant_id=2024586561"
      ],
      "discount": 20,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 300.19,
      "novelty": 7.87,
      "final_score": 5.7727
    },
    {
      "id": "8788",
      "title": "RIPNDIP Мужская Футболка Wasteland",
      "category_id": "29657131",
      "category_name": "RIPNDIP",
      "category_parent": "Популярные",
      "brand": "RIPNDIP",
      "gender": "Муж",
      "color": "CHARCOAL",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/2761/2886675145/SS-26_RIPNDIP_RNDSPR26139_CHARCOAL_0.jpg",
      "price": 5490,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "S",
        "M",
        "L",
        "XL"
      ],
      "variant_ids": [
        "2700010494360",
        "2700010494377",
        "2700010494384",
        "2700010494391"
      ],
      "urls": [
        "https://kixbox.ru/product/futbolka-kor-rukav-wasteland-tee?variant_id=2120219465",
        "https://kixbox.ru/product/futbolka-kor-rukav-wasteland-tee?variant_id=2120219457",
        "https://kixbox.ru/product/futbolka-kor-rukav-wasteland-tee?variant_id=2120219425",
        "https://kixbox.ru/product/futbolka-kor-rukav-wasteland-tee?variant_id=2120219441"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 134.56,
      "novelty": 9.45,
      "final_score": 4.9714
    },
    {
      "id": "7492",
      "title": "PLEASURES Мужская Толстовка Despair",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Pleasures",
      "gender": "Муж",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/8073/2581528457/AW-25_PLEASURES_P25F022-BLACK_BLACK_0.jpg",
      "price": 11495,
      "old_price": 22990,
      "in_stock": true,
      "sizes": [
        "L",
        "M",
        "XL"
      ],
      "variant_ids": [
        "2700010149727",
        "2700010149710",
        "2700010149734"
      ],
      "urls": [
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-despair-hoodie?variant_id=1932282881",
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-despair-hoodie?variant_id=1932282857",
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-despair-hoodie?variant_id=1932282849"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 76.34,
      "novelty": 8.45,
      "final_score": 4.7247
    },
    {
      "id": "7056",
      "title": "OBEY Мужская Рубашка Laurel Woven",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Obey",
      "gender": "Муж",
      "color": "MOSS GREEN MULTI",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/4105/2498547721/AW-25_OBEY_181200419_MOSS-GREEN-MULTI_0.jpg",
      "price": 7995,
      "old_price": 15990,
      "in_stock": true,
      "sizes": [
        "S",
        "XL",
        "XXL"
      ],
      "variant_ids": [
        "2700009831213",
        "2700009831244",
        "2700009831251"
      ],
      "urls": [
        "https://kixbox.ru/product/rubashka-dl-rukav-laurel-woven-2?variant_id=1901667177",
        "https://kixbox.ru/product/rubashka-dl-rukav-laurel-woven-2?variant_id=1901667137",
        "https://kixbox.ru/product/rubashka-dl-rukav-laurel-woven-2?variant_id=1901667185"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 37.46,
      "novelty": 10.04,
      "final_score": 4.7094
    },
    {
      "id": "7228",
      "title": "CARHARTT WIP Мужские Брюки Cole Cargo",
      "category_id": "29652357",
      "category_name": "СКИДКИ",
      "category_parent": "Каталог",
      "brand": "Carhartt WIP",
      "gender": "Муж",
      "color": "YOSEMITE (GARMENT DYED)",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6153/2537469961/AW-25_CARHARTT-WIP_I031218_YOSEMITE-_GARMENT-DYED__0.jpg",
      "price": 14693,
      "old_price": 20990,
      "in_stock": true,
      "sizes": [
        "29",
        "30",
        "33",
        "36",
        "34"
      ],
      "variant_ids": [
        "2700009854533",
        "2700009854540",
        "2700009854571",
        "2700009854595",
        "2700009854588"
      ],
      "urls": [
        "https://kixbox.ru/product/bryuki-kargo-relaxed-fit-cole-cargo-pant-276c1a?variant_id=1928938585",
        "https://kixbox.ru/product/bryuki-kargo-relaxed-fit-cole-cargo-pant-276c1a?variant_id=1928938577",
        "https://kixbox.ru/product/bryuki-kargo-relaxed-fit-cole-cargo-pant-276c1a?variant_id=1928938545",
        "https://kixbox.ru/product/bryuki-kargo-relaxed-fit-cole-cargo-pant-276c1a?variant_id=1928938529",
        "https://kixbox.ru/product/bryuki-kargo-relaxed-fit-cole-cargo-pant-276c1a?variant_id=1928938537"
      ],
      "discount": 30,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 46.48,
      "novelty": 9.45,
      "final_score": 4.6908
    },
    {
      "id": "7103",
      "title": "GRAMICCI Мужская Толстовка Original Freedom Zip",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "GRAMICCI",
      "gender": "Муж",
      "color": "BURNT ORANGE",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/4809/2498540233/AW-25_GRAMICCI_G5FU-J094_BURNT-ORANGE_0.jpg",
      "price": 8995,
      "old_price": 17990,
      "in_stock": true,
      "sizes": [
        "M"
      ],
      "variant_ids": [
        "2700010141677"
      ],
      "urls": [
        "https://kixbox.ru/product/tolstovka-s-kapyushonom-na-molnii-original-freedom-zip-hooded-sweatshirt?variant_id=1901672321"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 42.45,
      "novelty": 9.45,
      "final_score": 4.5832
    },
    {
      "id": "7278",
      "title": "FRED PERRY Мужской Кардиган Textured Zip Through",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Fred Perry",
      "gender": "Муж",
      "color": "560",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/2361/2569627961/AW-25_FRED-PERRY_K1304_560_0.jpg",
      "price": 12495,
      "old_price": 24990,
      "in_stock": true,
      "sizes": [
        "M",
        "L",
        "S",
        "XL"
      ],
      "variant_ids": [
        "2700009974897",
        "2700009974903",
        "2700009974880",
        "2700009974910"
      ],
      "urls": [
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1928945065",
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1928945057",
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1932281913",
        "https://kixbox.ru/product/kardigan-vyazanyy-na-molnii-textured-zip-through-cardigan?variant_id=1932281921"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 38.14,
      "novelty": 9.04,
      "final_score": 4.2605
    },
    {
      "id": "6024",
      "title": "PLEASURES Мужская Футболка Psycho Heavyweight",
      "category_id": "29651913",
      "category_name": "Одежда",
      "category_parent": "Мужское",
      "brand": "Pleasures",
      "gender": "Муж",
      "color": "MULTI",
      "season": "SU-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/7425/2035645697/SU-25_PLEASURES_P25SU020-MULTI_MULTI_0.jpg",
      "price": 5495,
      "old_price": 10990,
      "in_stock": true,
      "sizes": [
        "L",
        "M"
      ],
      "variant_ids": [
        "2700009720302",
        "2700009720296"
      ],
      "urls": [
        "https://kixbox.ru/product/futbolka-kor-rukav-psycho-heavyweight-shirt?variant_id=1072733185",
        "https://kixbox.ru/product/futbolka-kor-rukav-psycho-heavyweight-shirt?variant_id=1072733825"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 36.92,
      "novelty": 9.04,
      "final_score": 4.2238
    },
    {
      "id": "8944",
      "title": "CARHARTT WIP Мужская Рубашка Bolton",
      "category_id": "29669212",
      "category_name": "Новинки (29669212)",
      "category_parent": "Каталог",
      "brand": "Carhartt WIP",
      "gender": "Муж",
      "color": "ICARIA (GARMENT DYED)",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/5841/2894714577/SS-26_CARHARTT-WIP_I030238_ICARIA-_GARMENT-DYED__0.jpg",
      "price": 14990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "XXL"
      ],
      "variant_ids": [
        "2700010263782"
      ],
      "urls": [
        "https://kixbox.ru/product/rubashka-dl-rukav-ls-bolton-shirt-7bb896?variant_id=2133015641"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 132.36,
      "novelty": 7.87,
      "final_score": 4.1239
    },
    {
      "id": "7866",
      "title": "CARHARTT WIP Мужской Лонгслив Vista Waffle",
      "category_id": "29652357",
      "category_name": "СКИДКИ",
      "category_parent": "Каталог",
      "brand": "Carhartt WIP",
      "gender": "Муж",
      "color": "LAKERS (GARMENT DYED)",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/5825/2693322433/AW-25_CARHARTT-WIP_I035304_LAKERS-_GARMENT-DYED__0.jpg",
      "price": 11992,
      "old_price": 14990,
      "in_stock": true,
      "sizes": [
        "S",
        "M",
        "XXL",
        "XL",
        "XS"
      ],
      "variant_ids": [
        "2700009915999",
        "2700009916002",
        "2700009916033",
        "2700009916026",
        "2700009915982"
      ],
      "urls": [
        "https://kixbox.ru/product/dzhemper-ls-vista-waffle-t-shirt-cea3bf?variant_id=1953359529",
        "https://kixbox.ru/product/dzhemper-ls-vista-waffle-t-shirt-cea3bf?variant_id=1953359521",
        "https://kixbox.ru/product/dzhemper-ls-vista-waffle-t-shirt-cea3bf?variant_id=1953359561",
        "https://kixbox.ru/product/dzhemper-ls-vista-waffle-t-shirt-cea3bf?variant_id=1953359545",
        "https://kixbox.ru/product/dzhemper-ls-vista-waffle-t-shirt-cea3bf?variant_id=2062477065"
      ],
      "discount": 20,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 22.5,
      "novelty": 10.04,
      "final_score": 4.0736
    }
  ]
}
```
</details>

**Аналитический вывод**: API корректно обрабатывает текстовые фильтры. В выдачу попали исключительно товары со значением gender: "Муж". Ранжирование по убыванию final_score работает штатно (от 5.77 до 4.69), выводя наверх наиболее популярные и кликабельные модели в выбранной гендерной категории.

---

## 4. Кастомная выборка: Категория «Куртки» (`/api/pages/jackets`)

**Цель:** Проверить фильтрацию по текстовому совпадению категории.

* **Запрос:** `GET /api/pages/jackets?limit=10&sort=final_score&order=desc&in_stock=true&category_name=Куртки`

### Топ-5 выдачи

| Ранг | ID | Название | Категория | Final Score | Популярность |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 8375 | CARHARTT WIP Мужской Жилет Prentis | Куртки | 1.8502 | 4.59 |
| 2 | 7900 | CARHARTT WIP Мужская Куртка Og Active | Куртки | 1.3185 | 2.41 |
| 3 | 8628 | ROA Женская Ветровка Spine Stretch | Куртки | 0.5718 | 0.62 |
| 4 | 8588 | WASTED PARIS Мужской Бомбер Swarm Varsity | Куртки | 0.5456 | 0.59 |
| 5 | 9062 | GRAMICCI Мужская Куртка Taos Canvas | Куртки | 0.3867 | 0.39 |

<details>
<summary><b>📄 Показать полный JSON-ответ</b></summary>

```json
{
  "query_params": {
    "limit": 10,
    "sort": [
      "final_score:desc"
    ],
    "filter": [
      "in_stock = true AND category_name = 'Куртки'"
    ]
  },
  "hits": [
    {
      "id": "8375",
      "title": "CARHARTT WIP Мужской Жилет Prentis",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "Carhartt WIP",
      "gender": "Муж",
      "color": "BLACK / BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/2169/2910742649/AW-25_CARHARTT-WIP_I035698_BLACK---BLACK_0.jpg",
      "price": 22990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "L"
      ],
      "variant_ids": [
        "2700009897776"
      ],
      "urls": [
        "https://kixbox.ru/product/zhilet-flisovyy-prentis-vest-liner-2?variant_id=2062480129"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 4.59,
      "novelty": 10.04,
      "final_score": 1.8502
    },
    {
      "id": "7900",
      "title": "CARHARTT WIP Мужская Куртка Og Active",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "Carhartt WIP",
      "gender": "Муж",
      "color": "TOBACCO (STONE CANVAS)",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/2513/2592319953/AW-25_CARHARTT-WIP_I035891_TOBACCO-_STONE-CANVAS__0.jpg",
      "price": 42990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "XXL"
      ],
      "variant_ids": [
        "2700009899657"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-uteplennaya-s-kapyushonom-og-active-jacket-a48711?variant_id=1953365001"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 2.41,
      "novelty": 10.04,
      "final_score": 1.3185
    },
    {
      "id": "8628",
      "title": "ROA Женская Ветровка Spine Stretch",
      "category_id": "29652101",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "ROA",
      "gender": "Жен",
      "color": "DARK BROWN",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/8057/2910732153/SS-26_ROA_YBWW015FA06_DARK-BROWN_0.jpg",
      "price": 26990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "S",
        "L"
      ],
      "variant_ids": [
        "2700010493783",
        "2700010493806"
      ],
      "urls": [
        "https://kixbox.ru/product/vetrovka-spine-stretch-hooded-jacket?variant_id=2104259953",
        "https://kixbox.ru/product/vetrovka-spine-stretch-hooded-jacket?variant_id=2104259985"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.62,
      "novelty": 11.04,
      "final_score": 0.5718
    },
    {
      "id": "8588",
      "title": "WASTED PARIS Мужской Бомбер Swarm Varsity",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "WASTED PARIS",
      "gender": "Унисекс",
      "color": "FADED BROWN",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/2497/2910693825/SS-26_WASTED-PARIS_SWARM_VARSITY_JACKET_FADED-BROWN_0.jpg",
      "price": 36990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "M",
        "L",
        "XL"
      ],
      "variant_ids": [
        "2700010433567",
        "2700010433574",
        "2700010433581"
      ],
      "urls": [
        "https://kixbox.ru/product/bomber-swarm-varsity-jacket?variant_id=2104255129",
        "https://kixbox.ru/product/bomber-swarm-varsity-jacket?variant_id=2104255081",
        "https://kixbox.ru/product/bomber-swarm-varsity-jacket?variant_id=2104255041"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.59,
      "novelty": 11.04,
      "final_score": 0.5456
    },
    {
      "id": "9062",
      "title": "GRAMICCI Мужская Куртка Taos Canvas",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "GRAMICCI",
      "gender": "Муж",
      "color": "GREY REED",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/7497/2921815369/SS-26_GRAMICCI_G6SM-J009_GREY-REED_0.jpg",
      "price": 24990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "M",
        "L",
        "XL"
      ],
      "variant_ids": [
        "2700010518721",
        "2700010518738",
        "2700010518745"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-taos-canvas-jacket?variant_id=2133012817",
        "https://kixbox.ru/product/kurtka-taos-canvas-jacket?variant_id=2133012849",
        "https://kixbox.ru/product/kurtka-taos-canvas-jacket?variant_id=2133012825"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.39,
      "novelty": 11.04,
      "final_score": 0.3867
    },
    {
      "id": "8215",
      "title": "ANGLAN Мужской Бомбер Reversible Cwu Flight",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "ANGLAN",
      "gender": "Унисекс",
      "color": "BLACK",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/6753/2718431841/SS-26_ANGLAN_REVERSIBLE_CWU_FLIGHT_JACKET_BLACK_0.jpg",
      "price": 26990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "ONE SIZE"
      ],
      "variant_ids": [
        "2700010660864"
      ],
      "urls": [
        "https://kixbox.ru/product/bomber-reversible-cwu-flight-jacket"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.25,
      "novelty": 11.04,
      "final_score": 0.2633
    },
    {
      "id": "8486",
      "title": "HIKES Мужская Куртка Wind",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "HIKES",
      "gender": "Унисекс",
      "color": "BROWN",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/7521/2910649697/SS-26_HIKES_HK-JAKET-WIND_BROWN_0.jpg",
      "price": 10990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "S",
        "M",
        "L",
        "XL",
        "XXL"
      ],
      "variant_ids": [
        "2700010615499",
        "2700010615505",
        "2700010615512",
        "2700010615529",
        "2700010615536"
      ],
      "urls": [
        "https://kixbox.ru/product/vetrovka-wind-jacket?variant_id=2095590249",
        "https://kixbox.ru/product/vetrovka-wind-jacket?variant_id=2095590289",
        "https://kixbox.ru/product/vetrovka-wind-jacket?variant_id=2095590337",
        "https://kixbox.ru/product/vetrovka-wind-jacket?variant_id=2095590385",
        "https://kixbox.ru/product/vetrovka-wind-jacket?variant_id=2095590441"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.25,
      "novelty": 11.04,
      "final_score": 0.2633
    },
    {
      "id": "8216",
      "title": "ANGLAN Мужской Бомбер Reversible Cwu Flight",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "ANGLAN",
      "gender": "Унисекс",
      "color": "KHAKI",
      "season": "SS-26",
      "image_url": "https://static.insales-cdn.com/images/products/1/6937/2718432025/SS-26_ANGLAN_REVERSIBLE_CWU_FLIGHT_JACKET_KHAKI_0.jpg",
      "price": 26990,
      "old_price": 0,
      "in_stock": true,
      "sizes": [
        "ONE SIZE"
      ],
      "variant_ids": [
        "2700010660871"
      ],
      "urls": [
        "https://kixbox.ru/product/bomber-reversible-cwu-flight-jacket-2"
      ],
      "discount": 0,
      "is_sale": false,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.24,
      "novelty": 11.04,
      "final_score": 0.2579
    },
    {
      "id": "6641",
      "title": "DICKIES Мужская Куртка Eisenhower",
      "category_id": "29652022",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "DICKIES",
      "gender": "Унисекс",
      "color": "BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/5617/2498524657/AW-25_DICKIES_DK0A87O6BLK1_BLACK_0.jpg",
      "price": 11495,
      "old_price": 22990,
      "in_stock": true,
      "sizes": [
        "L"
      ],
      "variant_ids": [
        "2700010063764"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-uteplennaya-eisenhower-puffer?variant_id=1885249657"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.15,
      "novelty": 11.04,
      "final_score": 0.2026
    },
    {
      "id": "6830",
      "title": "WASTED PARIS Мужская Куртка Digicamo Reversible",
      "category_id": "29652101",
      "category_name": "Куртки",
      "category_parent": "Одежда",
      "brand": "WASTED PARIS",
      "gender": "Унисекс",
      "color": "CAMO WHITE/BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/7089/2498534321/AW-25_WASTED-PARIS_DIGICAMO_REVERSIBLE_PUFFER_JACKET_CAMO-WHITE-BLACK_0.jpg",
      "price": 19995,
      "old_price": 39990,
      "in_stock": true,
      "sizes": [
        "M"
      ],
      "variant_ids": [
        "2700010034818"
      ],
      "urls": [
        "https://kixbox.ru/product/kurtka-uteplennaya-s-kapyushonom-digicamo-reversible-puffer-jacket?variant_id=1891407121"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.15,
      "novelty": 11.04,
      "final_score": 0.2026
    }
  ]
}
```
</details>

**Аналитический вывод**: Выдача строго ограничена категорией "Куртки". Сортировка по final_score работает корректно.

---

## 5. Песочница: Проверка штрафов

**Цель:** Проверить работу бизнес-буста `BOOST_OUT_OF_STOCK` (множитель 0.05). Мы намеренно отключаем жесткий фильтр наличия (`in_stock=null`) и ищем женские товары на распродаже по всей базе, сортируя их по `final_score` (дополнительно вводим поиск по названию "Adidas").

* **Запрос:** `GET /api/search/custom?q=Adidas&limit=10&sort=final_score&order=desc&is_sale=true&gender=Жен`

### Выдача по запросу (Топ-5)

| Ранг | ID | Название | В наличии | Скидка | Final Score | Популярность |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 7922 | ADIDAS Женские Кроссовки Handball Spezial | **Да** | 20% | **1.4705** | 1.82 |
| 2 | 6154 | ADIDAS Женские Кеды Samba Lt | Нет | 50% | 0.1258 | 17.65 |
| 3 | 6169 | ADIDAS Женские Кеды Samba Lt | Нет | 50% | 0.0855 | 5.10 |
| 4 | 6201 | ADIDAS Женские Кеды Gazelle Indoor | Нет | 50% | 0.0463 | 1.66 |
| 5 | 6219 | ADIDAS Женские Кеды Gazelle Indoor | Нет | 50% | 0.0442 | 1.55 |

<details>
<summary><b>📄 Показать полный JSON-ответ</b></summary>

```json
{
  "query_params": {
    "limit": 10,
    "sort": [
      "final_score:desc"
    ],
    "filter": [
      "is_sale = true AND gender = 'Жен'"
    ]
  },
  "hits": [
    {
      "id": "7922",
      "title": "ADIDAS Женские Кроссовки Handball Spezial",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "MAROON/CREAM WHITE/GOLD MET.",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6913/2570148609/AW-25_ADIDAS_JP8726_MAROON-CREAM-WHITE-GOLD-MET._0.jpg",
      "price": 12792,
      "old_price": 15990,
      "in_stock": true,
      "sizes": [
        "UK4",
        "UK4.5",
        "UK5",
        "UK6",
        "UK6.5",
        "UK7"
      ],
      "variant_ids": [
        "2700010074937",
        "2700010074944",
        "2700010074951",
        "2700010074975",
        "2700010074982",
        "2700010074999"
      ],
      "urls": [
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-handball-spezial-w?variant_id=1953365745",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-handball-spezial-w?variant_id=1953365761",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-handball-spezial-w?variant_id=1953365769",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-handball-spezial-w?variant_id=1953365737",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-handball-spezial-w?variant_id=1953365721",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-handball-spezial-w?variant_id=1953365705"
      ],
      "discount": 20,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 1.82,
      "novelty": 11.04,
      "final_score": 1.4705
    },
    {
      "id": "6154",
      "title": "ADIDAS Женские Кеды Samba Lt",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "AURORA INK / CREAM WHITE / GOLD MET",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6930/2148236050/SS-25_ADIDAS_JH5705_AURORA-INK---CREAM-WHITE---GOLD-MET_0.jpg",
      "price": 8995,
      "old_price": 17990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhisintmaterialov-samba-lt-w?variant_id=1502292865"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 17.65,
      "novelty": 10.04,
      "final_score": 0.1258
    },
    {
      "id": "6169",
      "title": "ADIDAS Женские Кеды Samba Lt",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "CREAM WHITE / WARM SANDSTONE / GOLD MET",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6938/2148236058/SS-25_ADIDAS_JH5706_CREAM-WHITE---WARM-SANDSTONE---GOLD-MET_0.jpg",
      "price": 8995,
      "old_price": 17990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhisintmaterialov-samba-lt-w-2?variant_id=1502293377"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 5.1,
      "novelty": 11.04,
      "final_score": 0.0855
    },
    {
      "id": "6201",
      "title": "ADIDAS Женские Кеды Gazelle Indoor",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "CLEAR MINT / ACTIVE PURPLE / ICE LAVENDER",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/7007/2148236127/SS-25_ADIDAS_JQ0192_CLEAR-MINT---ACTIVE-PURPLE---ICE-LAVENDER_0.jpg",
      "price": 8495,
      "old_price": 16990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhisintmaterialov-gazelle-indoor-w?variant_id=1502297089"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 1.66,
      "novelty": 11.04,
      "final_score": 0.0463
    },
    {
      "id": "6219",
      "title": "ADIDAS Женские Кеды Gazelle Indoor",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "COURT GREEN / GLOW PINK / GUM 3",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6949/2148236069/SS-25_ADIDAS_JI2713_COURT-GREEN---GLOW-PINK---GUM-3_0.jpg",
      "price": 8495,
      "old_price": 16990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhitekstilya-gazelle-indoor-w"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 1.55,
      "novelty": 11.04,
      "final_score": 0.0442
    },
    {
      "id": "6196",
      "title": "ADIDAS Женские Кеды Handball Spezial",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "ACTIVE PURPLE / SOLAR GREEN / GUM4",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/7019/2148236139/SS-25_ADIDAS_JS0251_ACTIVE-PURPLE---SOLAR-GREEN---GUM4_0.jpg",
      "price": 8495,
      "old_price": 16990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhi-handball-spezial-w-3?variant_id=1502297601"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 1.52,
      "novelty": 11.04,
      "final_score": 0.0437
    },
    {
      "id": "6167",
      "title": "ADIDAS Женские Кеды Brmd",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "PUTTY MAUVE / SEMI FLASH AQUA / GUM 3",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/7038/2148236158/SS-25_ADIDAS_JS0256_PUTTY-MAUVE---SEMI-FLASH-AQUA---GUM-3_0.jpg",
      "price": 7995,
      "old_price": 15990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhi-brmd-w?variant_id=1502298497"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 1.14,
      "novelty": 11.04,
      "final_score": 0.0359
    },
    {
      "id": "6153",
      "title": "ADIDAS Женские Кеды Handball Spezial",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "CLEAR PINK / ARCTIC NIGHT / GUM 2",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6785/2148235905/SS-25_ADIDAS_IF6561_CLEAR-PINK---ARCTIC-NIGHT---GUM-2_0.jpg",
      "price": 8495,
      "old_price": 16990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhi-handball-spezial-w?variant_id=1502279681"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0.7,
      "novelty": 10.04,
      "final_score": 0.0227
    },
    {
      "id": "6168",
      "title": "ADIDAS Женские Кеды Handball Spezial",
      "category_id": "30647835",
      "category_name": "Under 10000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "ALUMINA / CORE BLACK / FTWR WHITE",
      "season": "SS-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/6808/2148235928/SS-25_ADIDAS_IF6562_ALUMINA---CORE-BLACK---FTWR-WHITE_0.jpg",
      "price": 8495,
      "old_price": 16990,
      "in_stock": false,
      "sizes": [],
      "variant_ids": [],
      "urls": [
        "https://kixbox.ru/product/kedy-nizkie-iz-kozhi-handball-spezial-w-2?variant_id=1502281601"
      ],
      "discount": 50,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0,
      "novelty": 11.04,
      "final_score": 0
    },
    {
      "id": "7927",
      "title": "ADIDAS Женские Кроссовки Italia 70s",
      "category_id": "30647836",
      "category_name": "Under 20000",
      "category_parent": "Каталог",
      "brand": "Adidas",
      "gender": "Жен",
      "color": "SPRING YELLOW/DARK BROWN/CORE BLACK",
      "season": "AW-25",
      "image_url": "https://static.insales-cdn.com/images/products/1/305/2570125617/AW-25_ADIDAS_JQ9071_SPRING-YELLOW-DARK-BROWN-CORE-BLACK_0.jpg",
      "price": 13592,
      "old_price": 16990,
      "in_stock": true,
      "sizes": [
        "UK4.5",
        "UK6.5",
        "UK5",
        "UK6",
        "UK4",
        "UK7",
        "UK5.5"
      ],
      "variant_ids": [
        "2700010075859",
        "2700010075897",
        "2700010075866",
        "2700010075880",
        "2700010075842",
        "2700010075903",
        "2700010075873"
      ],
      "urls": [
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953368769",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953369073",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953369137",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953368969",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953368905",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953368833",
        "https://kixbox.ru/product/krossovki-nizkie-iz-kozhitekstilya-italia-70s-w-2?variant_id=1953369025"
      ],
      "discount": 20,
      "is_sale": true,
      "is_new": false,
      "created_at": "2023-08-01T12:00:00Z",
      "popularity": 0,
      "novelty": 11.04,
      "final_score": 0
    }
  ]
}
```
</details>

**Аналитический вывод**: Товар на 1 месте имеет скромную популярность (1.82) и скидку 20%, но он в наличии, поэтому его final_score равен 1.4705 (с учетом буста). Товар на 2 месте значительно популярнее (17.65) и имеет скидку 50%, но из-за статуса in_stock = false его балл был умножен на 0.05, рухнув до 0.1258. Таким образом, бизнес-логика успешно вытесняет распроданные, но популярные товары в самый низ выдачи.