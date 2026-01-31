# ⚡ Быстрая настройка EmailJS

## 📍 Куда вставлять ключи

**Файл:** `js/main.js`  
**Строка:** ~480

Найдите объект конфигурации:
```javascript
const EMAILJS_CONFIG = {
  serviceId: 'service_mompp26',
  templateId: 'template_4t7v91m',
  publicKey: 'RjXJh8KwPrUj95Onp'
};
```

**Замените все три значения:**
- `'service_mompp26'` → ваш **Service ID**
- `'template_4t7v91m'` → ваш **Template ID**
- `'RjXJh8KwPrUj95Onp'` → ваш **Public Key**

---

## 📋 Где взять ключи?

1. **Public Key:** Dashboard → Account → General → API Keys → Public Key
2. **Service ID:** Dashboard → Email Services → ваш сервис → Service ID
3. **Template ID:** Dashboard → Email Templates → ваш шаблон → Template ID

---

## ✅ Проверка

1. Откройте сайт
2. Нажмите F12 (консоль браузера)
3. Заполните форму и отправьте
4. В консоли должно быть: `✅ EmailJS успешно отправлен:`

---

📖 **Полная инструкция:** см. файл `EMAILJS_INSTRUCTIONS.md`

