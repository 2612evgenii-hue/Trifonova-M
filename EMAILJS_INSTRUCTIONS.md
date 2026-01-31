# 📧 Полная инструкция по настройке EmailJS

## ⚠️ ВАЖНО: Прочитайте инструкцию полностью перед началом!

---

## Шаг 1: Регистрация в EmailJS

1. Перейдите на сайт: **https://www.emailjs.com/**
2. Нажмите кнопку **"Sign Up Free"** (бесплатная регистрация)
3. Заполните форму регистрации (email, пароль)
4. Подтвердите email адрес (проверьте почту)

---

## Шаг 2: Создание Email Service (Сервис отправки)

1. Войдите в **Dashboard**: https://dashboard.emailjs.com/
2. В левом меню выберите **"Email Services"**
3. Нажмите кнопку **"Add New Service"**
4. Выберите ваш email провайдер:
   - **Gmail** (рекомендуется)
   - **Outlook**
   - **Mail.ru**
   - Или другой провайдер
5. Следуйте инструкциям для подключения:
   - Для Gmail: войдите в свой аккаунт Google
   - Разрешите доступ EmailJS к отправке писем
6. После подключения вы увидите **Service ID**
   - Пример: `service_d6a900c`
   - **СКОПИРУЙТЕ ЭТОТ ID!**

---

## Шаг 3: Создание Email Template (Шаблон письма)

1. В левом меню выберите **"Email Templates"**
2. Нажмите кнопку **"Create New Template"**
3. Заполните форму:

   ### Настройки шаблона:

   **Template Name:** `Форма обратной связи`

   **Subject (Тема письма):**
   ```
   Новое сообщение с сайта KleverMed
   ```

   **Content (Содержимое письма):**
   ```
   Имя: {{from_name}}
   
   Телефон: {{from_phone}}
   
   Сообщение:
   {{message}}
   ```

   **To Email (Email получателя):**
   ```
   2612evgenii@gmail.com
   ```
   ⚠️ **ВАЖНО:** Укажите email, на который будут приходить письма!

   **From Name (Имя отправителя):**
   ```
   KleverMed Website
   ```

4. Нажмите кнопку **"Save"**
5. После сохранения вы увидите **Template ID**
   - Пример: `template_i6x7934`
   - **СКОПИРУЙТЕ ЭТОТ ID!**

---

## Шаг 4: Получение Public Key (Публичный ключ)

1. В левом меню выберите **"Account"** → **"General"**
2. Найдите раздел **"API Keys"**
3. Найдите **"Public Key"**
   - Пример: `f941thyvhxIIemZsG`
   - **СКОПИРУЙТЕ ЭТОТ КЛЮЧ!**

---

## Шаг 5: Вставка ключей в код

### Файл: `js/main.js`

Откройте файл `js/main.js` и найдите функцию `initContactForm()` (примерно строка 480).

Найдите объект конфигурации:
```javascript
const EMAILJS_CONFIG = {
  serviceId: 'service_mompp26',
  templateId: 'template_4t7v91m',
  publicKey: 'RjXJh8KwPrUj95Onp'
};
```

**Замените все три значения:**
- `'service_mompp26'` → ваш **Service ID** из Шага 2
- `'template_4t7v91m'` → ваш **Template ID** из Шага 3
- `'RjXJh8KwPrUj95Onp'` → ваш **Public Key** из Шага 4

---

## Шаг 6: Проверка подключения EmailJS SDK

Откройте файл `index.html` и найдите строку (примерно строка 37-40):

```html
<script
  type="text/javascript"
  src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"
></script>
```

**Убедитесь, что эта строка присутствует!** Если её нет - добавьте перед закрывающим тегом `</body>`.

---

## Шаг 7: Проверка работы

1. Откройте сайт в браузере
2. Откройте **Консоль разработчика** (нажмите F12)
3. Перейдите на вкладку **"Console"**
4. Заполните форму обратной связи:
   - Имя: `Тест`
   - Телефон: `+7 (999) 123-45-67`
   - Сообщение: `Тестовое сообщение`
5. Нажмите кнопку **"Отправить запрос"**
6. Проверьте консоль:
   - ✅ Если видите `✅ EmailJS успешно отправлен:` - всё работает!
   - ❌ Если видите `❌ Ошибка отправки формы:` - проверьте настройки

---

## 🔍 Решение проблем

### Ошибка: "EmailJS SDK не загружен"
**Решение:**
- Проверьте, что скрипт EmailJS подключен в `index.html`
- Проверьте подключение к интернету
- Обновите страницу (Ctrl+F5)

### Ошибка: Status 401 (Unauthorized)
**Решение:**
- Проверьте, что Public Key вставлен правильно в `js/main.js`
- Убедитесь, что ключ скопирован полностью, без пробелов
- Проверьте, что ключ активен в EmailJS Dashboard

### Ошибка: Status 404 (Not Found)
**Решение:**
- Проверьте Service ID в `js/main.js` - должен совпадать с ID в Dashboard
- Проверьте Template ID в `js/main.js` - должен совпадать с ID в Dashboard
- Убедитесь, что Service и Template **опубликованы** (не в черновиках)

### Письма не приходят
**Решение:**
1. Проверьте папку **"Спам"** в почтовом ящике
2. Проверьте, что в настройках Template указан правильный **To Email**
3. Проверьте лимиты бесплатного плана (200 писем/месяц)
4. Проверьте настройки Email Service в EmailJS Dashboard

### Ошибка в консоли: "emailjs is not defined"
**Решение:**
- Убедитесь, что скрипт EmailJS загружается **ДО** инициализации формы
- Проверьте порядок подключения скриптов в `index.html`
- EmailJS должен быть подключен перед `main.js`

---

## 📋 Чек-лист перед запуском

- [ ] Зарегистрирован аккаунт в EmailJS
- [ ] Создан Email Service и скопирован Service ID
- [ ] Создан Email Template и скопирован Template ID
- [ ] Скопирован Public Key из настроек аккаунта
- [ ] Все ключи вставлены в `js/main.js`
- [ ] EmailJS SDK подключен в `index.html`
- [ ] В Template указан правильный To Email
- [ ] Проверена работа через консоль браузера

---

## 💡 Полезные ссылки

- **EmailJS Dashboard:** https://dashboard.emailjs.com/
- **Документация EmailJS:** https://www.emailjs.com/docs/
- **Поддержка EmailJS:** https://www.emailjs.com/support/

---

## ⚙️ Текущие настройки (для справки)

Если вы уже настроили EmailJS, вот что должно быть в коде:

**В `js/main.js` (строка ~480):**
```javascript
const EMAILJS_CONFIG = {
  serviceId: 'ВАШ_SERVICE_ID',
  templateId: 'ВАШ_TEMPLATE_ID',
  publicKey: 'ВАШ_PUBLIC_KEY'
};
```

**В `js/main.js` (строка ~590):**
```javascript
await emailjs.send(
  EMAILJS_CONFIG.serviceId,
  EMAILJS_CONFIG.templateId,
  templateParams,
  {
    publicKey: EMAILJS_CONFIG.publicKey
  }
);
```

**В `index.html` (строка ~37-40):**
```html
<script
  type="text/javascript"
  src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"
></script>
```

---

## ✅ Готово!

После выполнения всех шагов форма должна работать. Если возникли проблемы - проверьте консоль браузера (F12) для детальной информации об ошибках.

