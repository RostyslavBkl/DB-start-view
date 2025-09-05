# Enum-и

## sex

  male | female | other — контрольований перелік для статі користувача.

## height_unit

  cm | in | ft_in — формат відображення/вводу зросту в UI.

## weight_unit

  kg | lb | st_lb — формат відображення/вводу ваги в UI.

## meal_type

  breakfast | lunch | dinner | snack | other — категорія прийому їжі.

## timezones

  Призначення: довідник IANA-таймзон для валідації й зовнішніх ключів.

  tz_name text [pk] — унікальна назва TZ (наприклад, Europe/Kyiv, America/New_York).

### Зв’язки (FK):

  user_profiles.timezone -> timezones.tz_name

  diary_days.timezone -> timezones.tz_name

# Таблиці
## users

### Призначення: облікові записи.

  id bigserial [pk] — сурогатний первинний ключ.

  email citext [unique] — унікальна адреса з нечутливістю до регістру.

  password_hash text — хеш пароля.

  created_at timestamptz [not null, default: now()] — штамп створення.

### Зв’язки (1 → ∞):

  user_profiles.user_id

  nutrition_goals.user_id

  recipes.user_id

  diary_days.user_id

## user_profiles

### Призначення: персональні дані й налаштування одиниць виміру.

  user_id bigint [pk, ref: > users.id, not null] — 1:1 із users.

  display_name text — відображуване ім’я.

  sex sex — статева приналежність (enum).

  birth_date date — дата народження.

  height_cm numeric(5,2) — канонічний зріст у сантиметрах.

  weight_kg numeric(6,3) — канонічна вага в кілограмах.

  preferred_height_unit height_unit [not null, default: 'cm']

  preferred_weight_unit weight_unit [not null, default: 'kg']

  timezone text [not null, ref: > timezones.tz_name] — поточна IANA-таймзона профілю.

### Інваріанти/нотатки:

  Зберігаємо канонічно (см/кг), UI конвертує туди-й-назад за преференціями.

## nutrition_goals

### Призначення: часові інтервали цілей харчування.

  id bigserial [pk]
  
  user_id bigint [not null, ref: > users.id]
  
  start_date date [not null]
  
  end_date date
  
  target_calories int
  
  protein_g numeric(7,2)
  
  fat_g numeric(7,2)
  
  carbs_g numeric(7,2)

### Рекомендації:

  Логіка перетинів інтервалів — у застосунку або через унікальні часткові індекси.

## recipes

### Призначення: користувацькі страви, що складаються з інгредієнтів.

  id bigserial [pk]
  
  user_id bigint [not null, ref: > users.id]
  
  name text [not null]
  
  servings numeric(8,3) [not null]

### Індекси:

  (user_id, name) [unique]

### Зв’язки (1 → ∞):

  recipe_items.recipe_id
  
  meal_items.recipe_id (опосередковано)

## recipe_items

### Призначення: інгредієнти рецепта у грамах, з посиланням на зовнішній продукт FatSecret.

  recipe_id bigint [not null, ref: > recipes.id]
  
  line_no int [not null]
  
  fatsecret_food_id text [not null]
  
  grams numeric(12,4) [not null]

### Первинний ключ: (recipe_id, line_no)

### Інваріанти:

  grams > 0 (валідувати в БД/коді).
  
  Розрахунок нутрієнтів виконується у застосунку.

## diary_days

### Призначення: денні записи щоденника з фіксацією локальної дати й таймзони.
  
  id bigserial [pk]
  
  user_id bigint [not null, ref: > users.id]
  
  date date [not null]
  
  timezone text [not null, ref: > timezones.tz_name]
  
  note text
  
  planned boolean [not null, default: false]

### Індекси:

  (user_id, date, timezone) [unique]

### Зв’язки (1 → ∞):

  meals.diary_day_id

## meals

### Призначення: прийоми їжі в межах дня.

  id bigserial [pk]

  diary_day_id bigint [not null, ref: > diary_days.id]

  meal_type meal_type [not null]

  name text

### Зв’язки (1 → ∞):

  meal_items.meal_id

### Рекомендації:

  Додати sort_order, created_at, updated_at для стабільного UI й аудиту.

## meal_items

### Призначення: конкретні позиції прийому.

  id bigserial [pk]

  meal_id bigint [not null, ref: > meals.id]
  
  fatsecret_food_id text
  
  recipe_id bigint [ref: > recipes.id]
  
  grams numeric(12,4)

  recipe_servings numeric(10,3)

### Інваріанти:

  Взаємовиключність: або (fatsecret_food_id + grams > 0), або (recipe_id + recipe_servings > 0).
  
  Обидві пари одночасно — заборонені.
  
  Нульові/негативні кількості — заборонені.

### Агрегації (у застосунку):

  Якщо fatsecret_food_id → нутрієнти = (grams / 100) × профіль_на_100г.
  
  Якщо recipe_id → нутрієнти = per_serving(recipe) × recipe_servings.

### Референси (зведено)

  user_profiles.user_id → users.id (1:1)
  
  user_profiles.timezone → timezones.tz_name
  
  nutrition_goals.user_id → users.id (1:∞)
  
  recipes.user_id → users.id (1:∞)
  
  recipe_items.recipe_id → recipes.id (1:∞ усередині рецепта)
  
  diary_days.user_id → users.id (1:∞)
  
  diary_days.timezone → timezones.tz_name
  
  meals.diary_day_id → diary_days.id (1:∞)
  
  meal_items.meal_id → meals.id (1:∞)
  
  meal_items.recipe_id → recipes.id (опціонально)

### Індекси (зведено)

  users.email [unique]
  
  recipes (user_id, name) [unique]
  
  diary_days (user_id, date, timezone) [unique]
  
  meals(diary_day_id), meal_items(meal_id), recipe_items(recipe_id) — залежно від патернів запитів.

## Короткі пояснення для бізнес/команди

### Канонічні одиниці:
  У БД зберігаємо зріст/вагу/їжу в см/кг/грамах для точних розрахунків. Користувач бачить і вводить у своїх одиницях — це керується preferred_height_unit та preferred_weight_unit.

### Рецепти vs інгредієнти:
  Складні страви збираємо з інгредієнтів (грами × профіль на 100 г). У щоденнику можна логувати або як рецепт, або як набір інгредієнтів.

### Таймзони:
  Локальна дата дня/логів не «пливе» при зміні налаштувань. Ми фіксуємо TZ на момент запису і валідуємо її через довідник timezones.
