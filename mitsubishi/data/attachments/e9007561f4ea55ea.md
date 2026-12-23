# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/mitsubishi/tests/ui/smoke.spec.ts >> Mitsubishi: smoke >> Файли для завантаження доступні
- Location: projects/mitsubishi/tests/ui/smoke.spec.ts:83:3

# Error details

```
Error: Знайдено посилань на файли

expect(received).toBeGreaterThan(expected)

Expected: > 0
Received:   0
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - banner [ref=e2]:
    - generic [ref=e4]:
      - generic [ref=e5]:
        - link "Mitsubishi Electric" [ref=e6] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/mitsubishi-electric
          - text: MitsubishiElectric
        - link "Home" [ref=e7] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/
          - img "Mitsubishi" [ref=e8]
        - link "Mitsubishi Heavy" [ref=e9] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/mitsubishi-heavy
          - text: MitsubishiHeavy
      - generic [ref=e10]: Офіційний дилерв Україні
      - generic [ref=e11]:
        - link "+380 95 301 81 05" [ref=e12] [cursor=pointer]:
          - /url: tel:+380953018105
        - link "Замовити дзвінок" [ref=e17] [cursor=pointer]:
          - /url: "#leadOrderPopup"
    - generic [ref=e19]:
      - navigation "Main navigation" [ref=e20]:
        - button "Каталог" [ref=e21] [cursor=pointer]
        - link "Акції" [ref=e24] [cursor=pointer]:
          - /url: /promotion
        - link "Гарантія" [ref=e25] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/garantiya
        - link "Оплата і доставка" [ref=e26] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/oplata-i-dostavka
        - link "Співпраця" [ref=e27] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/priglashaem-k-sotrudnichestvu-2
        - link "Статті" [ref=e28] [cursor=pointer]:
          - /url: /novosti
        - link "Контакти" [ref=e29] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/kontakty
        - link "Кредит" [ref=e30] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/kredutna-programa
        - link "Оферта" [ref=e31] [cursor=pointer]:
          - /url: /publichnyi-dohovir-oferta
      - generic [ref=e32]:
        - button "Пошук" [ref=e34] [cursor=pointer]
        - link [ref=e43] [cursor=pointer]:
          - /url: "#"
          - img "uk" [ref=e44]
          - text: Українська
  - main [ref=e45]:
    - generic [ref=e46]:
      - generic [ref=e47]:
        - link "Головна" [ref=e48] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua/
        - generic [ref=e49]: /
        - generic [ref=e50]: Скачати каталог
      - article [ref=e51]:
        - generic [ref=e52]:
          - paragraph [ref=e53]: Актуальні каталоги
          - heading "Скачати каталог" [level=1] [ref=e54]
          - paragraph [ref=e55]: Скачайте каталоги Mitsubishi Heavy та Mitsubishi Electric у форматі Excel.
        - generic [ref=e57]:
          - paragraph [ref=e58]: Актуальні прайси оновлюються менеджерами. Залиште заявку або зателефонуйте — надішлемо свіжий каталог у зручному форматі.
          - paragraph [ref=e59]:
            - link "+380 95 301 81 05 Завантажити" [ref=e60] [cursor=pointer]:
              - /url: tel:+380953018105
          - paragraph [ref=e61]:
            - link "info@mitsubishi.kh.ua Завантажити" [ref=e62] [cursor=pointer]:
              - /url: mailto:info@mitsubishi.kh.ua
          - paragraph [ref=e63]:
            - link "Підібрати кондиціонер Завантажити" [ref=e64] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/podobrat-kondicioner
  - contentinfo [ref=e65]:
    - generic [ref=e66]:
      - generic [ref=e67]:
        - generic [ref=e68]:
          - generic [ref=e69]:
            - link "MITSUBISHI ELECTRIC" [ref=e70] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/mitsubishi-electric
              - text: MITSUBISHIELECTRIC
            - link "Home" [ref=e71] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/
              - img "Mitsubishi" [ref=e72]
            - link "MITSUBISHI HEAVY" [ref=e73] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/mitsubishi-heavy
              - text: MITSUBISHIHEAVY
          - paragraph [ref=e74]: Офіційний дилер кліматичного обладнання Mitsubishi Electric та Mitsubishi Heavy в Україні. Професійні рішення для вашого комфорту з повною гарантією якості.
        - generic [ref=e75]:
          - heading "Каталог" [level=3] [ref=e76]
          - navigation "Каталог" [ref=e77]:
            - link "Для дому" [ref=e78] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/produkciya/nastennye-split-sistemy/
            - link "Для комерційних приміщень" [ref=e79] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/produkciya/potolochnye/
            - link "Для промислових приміщень" [ref=e80] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/multizonalnye-vrf-sistemy/
            - link "Системи обробки повітря" [ref=e81] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/produkciya/rekuperativnaya-ventilyaciya-lossnay/
            - link "Внутрішні блоки" [ref=e82] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/produkciya/nastennye-vnutrennie-bloki/
            - link "Внутрішні блоки VRF-систем" [ref=e83] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/produkciya/nastennye-dlya-vrf-sistem/
            - link "Для серверних приміщень" [ref=e84] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/nastennye-splitsistemy/
            - link "Комплектуючі та аксесуари" [ref=e85] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/category/produkciya/aksessuary/
        - generic [ref=e86]:
          - heading "Інформація" [level=3] [ref=e87]
          - navigation "Інформація" [ref=e88]:
            - link "Акції" [ref=e89] [cursor=pointer]:
              - /url: /promotion
            - link "Гарантія" [ref=e91] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/garantiya
            - link "Оплата і доставка" [ref=e92] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/oplata-i-dostavka
            - link "Співпраця" [ref=e93] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/priglashaem-k-sotrudnichestvu-2
            - link "Статті" [ref=e94] [cursor=pointer]:
              - /url: /novosti
            - link "Контакти" [ref=e95] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/kontakty
            - link "Кредит" [ref=e96] [cursor=pointer]:
              - /url: https://mitsubishi.kh.ua/kredutna-programa
            - link "Оферта" [ref=e97] [cursor=pointer]:
              - /url: /publichnyi-dohovir-oferta
        - generic [ref=e98]:
          - heading "Контакти" [level=3] [ref=e99]
          - generic [ref=e100]:
            - generic [ref=e103]:
              - generic [ref=e104]: Телефон
              - link "+380 95 301 81 05" [ref=e105] [cursor=pointer]:
                - /url: tel:+380953018105
            - generic [ref=e108]:
              - generic [ref=e109]: Email
              - link "info@mitsubishi.kh.ua" [ref=e110] [cursor=pointer]:
                - /url: mailto:info@mitsubishi.kh.ua
            - generic [ref=e113]:
              - generic [ref=e114]: Адреса
              - text: Україна, 61037, Харківська обл., місто Харків, Проспект Героїв Харкова, будинок 199/1
      - generic [ref=e115]:
        - link "\"Кондиціонери Mitsubishi Electric та Mitsubishi Heavy. Харків\"." [ref=e116] [cursor=pointer]:
          - /url: https://mitsubishi.kh.ua
        - generic [ref=e117]: Всі права захищені. © 2006-2026
      - generic [ref=e119]:
        - heading "Харків" [level=4] [ref=e120]
        - link "+380 95 301 81 05" [ref=e121] [cursor=pointer]:
          - /url: tel:+380953018105
```

# Test source

```ts
  1  | import { checkUrls, collectLinks, formatLinkReport, isBroken } from '@climate4u/core';
  2  | import { expect, test } from '../../fixtures';
  3  | 
  4  | /**
  5  |  * Smoke Mitsubishi (mitsubishi.kh.ua). Нічого не створює на сайті, безпечний для prod.
  6  |  * Сайт без кошика: купівля — через попап «Купити в 1 клік», тож тестів кошика й оформлення тут немає.
  7  |  * Локатори — у ../../pages (власна тема сайту, не WooCommerce).
  8  |  */
  9  | test.describe('Mitsubishi: smoke', { tag: '@smoke' }, () => {
  10 |   test('Головна сторінка відкривається без JS-помилок', async ({ page, home, pageErrors }) => {
  11 |     const res = await home.open();
  12 |     expect(res?.status(), 'HTTP статус головної').toBeLessThan(400);
  13 |     await expect(page).toHaveTitle(/\S/);
  14 |     await expect(home.header.root).toBeVisible();
  15 |     await expect(home.header.logo).toBeVisible();
  16 |     await expect(home.header.nav).toBeVisible();
  17 |     expect(pageErrors, 'JS-помилки на головній').toEqual([]);
  18 |   });
  19 | 
  20 |   test('Логотип веде на головну', async ({ page, home, catalog }) => {
  21 |     await catalog.open();
  22 |     await home.header.logo.click();
  23 |     await expect(page).toHaveURL(/\/$/);
  24 |   });
  25 | 
  26 |   test('Ключові сторінки відповідають без помилок', async ({ request, site }) => {
  27 |     const paths = ['/', site.paths.catalog, site.paths.contacts, ...site.data.keyPages].filter(
  28 |       (p): p is string => Boolean(p),
  29 |     );
  30 |     for (const path of paths) {
  31 |       const res = await request.get(path);
  32 |       expect.soft(res.status(), `HTTP статус ${path}`).toBeLessThan(400);
  33 |     }
  34 |   });
  35 | 
  36 |   test('Пошук по сайту знаходить результати', async ({ page, home, search, site }) => {
  37 |     await home.open();
  38 |     await search.search(site.data.searchQuery);
  39 |     await expect(page).toHaveURL(/[?&]s=/);
  40 |     await expect(search.results.first()).toBeVisible();
  41 |   });
  42 | 
  43 |   test('Пошук по каталогу за моделлю знаходить товари цієї моделі', async ({ home, search, catalog, site }) => {
  44 |     await home.open();
  45 |     await search.search(site.data.catalogQuery);
  46 |     await expect(search.results.first()).toBeVisible();
  47 |     // перевіряємо зміст результату — тут текст і є предметом перевірки
  48 |     await expect(catalog.productTitleLinks.first()).toContainText(site.data.catalogQuery);
  49 |   });
  50 | 
  51 |   test('Категорія каталогу показує товари', async ({ catalog }) => {
  52 |     const res = await catalog.open();
  53 |     expect(res?.status()).toBeLessThan(400);
  54 |     await expect(catalog.products.first()).toBeVisible();
  55 |     await expect(catalog.foundCount).toHaveText(/^[1-9]\d*$/);
  56 |   });
  57 | 
  58 |   test('Картка товару: назва, ціна, кнопка «Купити в 1 клік»', async ({ catalog, product }) => {
  59 |     await catalog.open();
  60 |     await catalog.openProduct(0);
  61 |     await expect(product.title).toBeVisible();
  62 |     await expect(product.price).toBeVisible();
  63 |     await expect(product.oneClickBuyButton).toBeVisible();
  64 |   });
  65 | 
  66 |   test('«Купити в 1 клік» відкриває форму замовлення з телефоном', async ({ catalog, product, oneClick }) => {
  67 |     await catalog.open();
  68 |     await catalog.openProduct(0);
  69 |     await product.oneClickBuyButton.click();
  70 |     await expect(oneClick.dialog).toBeVisible();
  71 |     await expect(oneClick.phoneInput).toBeVisible();
  72 |     await expect(oneClick.submitButton).toBeEnabled();
  73 |   });
  74 | 
  75 |   test('«Замовити дзвінок» відкриває форму з полем телефону', async ({ home, callback }) => {
  76 |     await home.open();
  77 |     await callback.open();
  78 |     await expect(callback.dialog).toBeVisible();
  79 |     await expect(callback.phoneInput).toBeVisible();
  80 |     await expect(callback.submitButton).toBeEnabled();
  81 |   });
  82 | 
  83 |   test('Файли для завантаження доступні', async ({ page, home, request, site }, testInfo) => {
  84 |     const links: string[] = [];
  85 |     for (const path of site.data.documentPages) {
  86 |       await home.open(path);
  87 |       links.push(...(await collectLinks(page, 'body', { match: /\.(pdf|docx?|xlsx?|zip|dwg)(\?|$)/i })));
  88 |     }
> 89 |     expect(links.length, 'Знайдено посилань на файли').toBeGreaterThan(0);
     |                                                        ^ Error: Знайдено посилань на файли
  90 |     const results = await checkUrls(request, links);
  91 |     await testInfo.attach('documents.tsv', { body: formatLinkReport(results), contentType: 'text/plain' });
  92 |     expect(results.filter(isBroken), 'Биті посилання на файли').toEqual([]);
  93 |   });
  94 | });
  95 | 
```