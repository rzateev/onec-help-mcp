# 📚 Справка 1С:Enterprise

Эта папка предназначена для файлов справки платформы 1С.

## 📂 Структура

Создайте подпапки для каждой версии платформы:

```
data/help1c/
├── 8.3.24/
│   ├── shcntx_ru.hbk
│   └── shcntx_root.hbk
├── 8.3.25/
│   ├── shcntx_ru.hbk
│   └── shcntx_root.hbk
└── 8.3.26/
    ├── shcntx_ru.hbk
    └── shcntx_root.hbk
```

## 📥 Откуда взять файлы?

**Windows:**
```
C:\Program Files\1cv8\<версия>\bin\
```

**Linux:**
```
/opt/1cv8/<версия>/bin/
```

Скопируйте два файла:
- `shcntx_ru.hbk` — справка на русском языке
- `shcntx_root.hbk` — корневая справка

## 🚀 Пример

```bash
# Создайте папку для версии 8.3.26
mkdir -p data/help1c/8.3.26

# Скопируйте файлы справки
cp "C:\Program Files\1cv8\8.3.26.XXXX\bin\shcntx_ru.hbk" data/help1c/8.3.26/
cp "C:\Program Files\1cv8\8.3.26.XXXX\bin\shcntx_root.hbk" data/help1c/8.3.26/
```

После этого запустите индексацию:
```
Вызови тул manage_platform_help с action="index" и version="8.3.26"
```
