# Еда без труда — product spec

## Product

«Еда без труда» — приложение для планирования питания: пользователь отмечает продукты, которые ест регулярно или редко, выбирает цель, вводит КБЖУ при необходимости и получает меню на неделю с блюдами, граммовками, рецептами и списком покупок.

## Roles

| Role | Description |
| --- | --- |
| user | Человек, который планирует питание для себя и хранит свои предпочтения, цели и меню. |
| app | Система, которая считает КБЖУ, генерирует меню и рецепты по выбранным продуктам. |

## Key scenarios

1. Пользователь проходит онбординг: отмечает знакомые продукты, разделяет их на регулярные и редкие, выбирает цель питания.
2. Пользователь вводит дневную цель по белкам, жирам и углеводам, если хочет работать с весом по своим цифрам.
3. Приложение генерирует меню на 7 дней: завтрак, обед, ужин и перекус на каждый день.
4. Пользователь открывает блюдо, смотрит ингредиенты, КБЖУ и рецепт.
5. Пользователь получает список покупок по недельному меню.

## Data

### UserProfile

Профиль пользователя и текущие настройки питания.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| display_name | text | yes | Имя пользователя, если появится аккаунт или персонализация. |
| goal | enum | no | `weight` или `energy`. |
| daily_protein_g | integer | yes | Цель по белкам в сутки; нужна для `weight`. |
| daily_fat_g | integer | yes | Цель по жирам в сутки; нужна для `weight`. |
| daily_carbs_g | integer | yes | Цель по углеводам в сутки; нужна для `weight`. |
| products_version | integer | no | Версия продуктового справочника, с которой пользователь проходил выбор продуктов. |
| created_at | datetime | no | Дата создания профиля. |
| updated_at | datetime | no | Дата последнего изменения профиля. |

### FoodCategory

Категория продукта: овощи, фрукты, молочные продукты, крупы и так далее.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| name | text | no | Название категории на русском. |
| sort_order | integer | no | Порядок показа в интерфейсе. |
| created_at | datetime | no | Дата создания записи. |

### Product

Продукт из справочника с КБЖУ на 100 г.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| food_category_id | uuid | no | Foreign key to `FoodCategory.id`. |
| name | text | no | Название продукта ровно в том виде, как его использует генератор меню. |
| state | text | no | Состояние для КБЖУ: сырой, вареный, запеченный, готовый. |
| kcal_per_100g | integer | no | Калории на 100 г. |
| protein_per_100g | decimal | no | Белки на 100 г. |
| fat_per_100g | decimal | no | Жиры на 100 г. |
| carbs_per_100g | decimal | no | Углеводы на 100 г. |
| note | text | yes | Уточнение: усреднение, жирность, особый случай. |
| is_active | boolean | no | Можно ли использовать продукт в новых меню. |
| created_at | datetime | no | Дата создания записи. |
| updated_at | datetime | no | Дата последнего изменения. |

### UserProductPreference

Связка пользователя и продукта: ест ли пользователь этот продукт и насколько часто.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| user_profile_id | uuid | no | Foreign key to `UserProfile.id`. |
| product_id | uuid | no | Foreign key to `Product.id`. |
| status | enum | no | `eaten`, `regular`, `occasional`, `excluded`. |
| source | enum | no | `onboarding`, `product_diff`, `manual_edit`. |
| created_at | datetime | no | Дата создания предпочтения. |
| updated_at | datetime | no | Дата последнего изменения. |

### MealPlan

Сгенерированное недельное меню для конкретного пользователя.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| user_profile_id | uuid | no | Foreign key to `UserProfile.id`. |
| title | text | yes | Название плана, например "Меню на неделю". |
| goal | enum | no | Цель, под которую был создан план: `weight` или `energy`. |
| starts_on | date | yes | Дата начала недели, если пользователь захочет календарное планирование. |
| status | enum | no | `draft`, `active`, `archived`. |
| generated_prompt_snapshot | text | yes | Текст промпта или краткий снимок условий генерации. |
| created_at | datetime | no | Дата создания меню. |
| updated_at | datetime | no | Дата последнего изменения. |

### Meal

Один прием пищи внутри недельного меню.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| meal_plan_id | uuid | no | Foreign key to `MealPlan.id`. |
| day_index | integer | no | День недели: 1-7. |
| meal_type | enum | no | `breakfast`, `lunch`, `dinner`, `snack`. |
| name | text | no | Название блюда. |
| description | text | yes | Короткое описание блюда. |
| target_kcal | integer | yes | Целевые калории для приема пищи. |
| target_protein_g | decimal | yes | Целевые белки. |
| target_fat_g | decimal | yes | Целевые жиры. |
| target_carbs_g | decimal | yes | Целевые углеводы. |
| actual_kcal | integer | no | Рассчитанные калории по ингредиентам. |
| actual_protein_g | decimal | no | Рассчитанные белки. |
| actual_fat_g | decimal | no | Рассчитанные жиры. |
| actual_carbs_g | decimal | no | Рассчитанные углеводы. |
| deviation_ratio | decimal | yes | Максимальное отклонение от цели по КБЖУ. |
| recipe_steps | json | yes | Шаги рецепта, если пользователь открыл рецепт. |
| recipe_time_minutes | integer | yes | Время приготовления. |
| recipe_difficulty | enum | yes | `easy`, `medium`, `hard`. |
| recipe_tips | text | yes | Короткая заметка к рецепту. |
| created_at | datetime | no | Дата создания блюда. |
| updated_at | datetime | no | Дата последнего изменения. |

### MealIngredient

Ингредиент и граммовка внутри конкретного блюда.

| field | type | nullable | note |
| --- | --- | --- | --- |
| id | uuid | no | Primary key. |
| meal_id | uuid | no | Foreign key to `Meal.id`. |
| product_id | uuid | no | Foreign key to `Product.id`. |
| grams | integer | no | Граммовка продукта в блюде. |
| sort_order | integer | no | Порядок ингредиента в списке. |
| created_at | datetime | no | Дата создания записи. |

## Relationships

| From | To | Cardinality | FK column | Meaning |
| --- | --- | --- | --- | --- |
| FoodCategory | Product | 1:N | `Product.food_category_id` | Одна категория содержит много продуктов. |
| UserProfile | UserProductPreference | 1:N | `UserProductPreference.user_profile_id` | Один пользователь хранит много продуктовых предпочтений. |
| Product | UserProductPreference | 1:N | `UserProductPreference.product_id` | Один продукт может быть выбран многими пользователями. |
| UserProfile | Product | N:M | через `UserProductPreference` | Пользователь выбирает много продуктов, продукт может встречаться у многих пользователей. |
| UserProfile | MealPlan | 1:N | `MealPlan.user_profile_id` | Один пользователь может иметь много сгенерированных меню. |
| MealPlan | Meal | 1:N | `Meal.meal_plan_id` | Одно недельное меню содержит 28 приемов пищи. |
| Meal | MealIngredient | 1:N | `MealIngredient.meal_id` | Одно блюдо состоит из нескольких ингредиентов. |
| Product | MealIngredient | 1:N | `MealIngredient.product_id` | Один продукт может входить в разные блюда. |

## Lookups

| lookup | values | note |
| --- | --- | --- |
| `goal` | `weight`, `energy` | Работа с весом по КБЖУ или меню для энергии. |
| `preference_status` | `eaten`, `regular`, `occasional`, `excluded` | Как пользователь относится к продукту. |
| `preference_source` | `onboarding`, `product_diff`, `manual_edit` | Откуда появилось предпочтение. |
| `meal_plan_status` | `draft`, `active`, `archived` | Жизненный цикл меню. |
| `meal_type` | `breakfast`, `lunch`, `dinner`, `snack` | Тип приема пищи. |
| `recipe_difficulty` | `easy`, `medium`, `hard` | Сложность рецепта в технической схеме; в UI можно показывать по-русски. |

## ASCII ERD

```text
┌──────────────────┐
│   UserProfile    │
│──────────────────│
│ id               │
│ goal             │
│ daily_*_g        │
│ products_version │
└───────┬──────────┘
        │ has (1:N)
        ▼
┌─────────────────────────┐        belongs_to (N:1)       ┌──────────────┐
│ UserProductPreference   │───────────────────────────────▶│   Product    │
│─────────────────────────│                                │──────────────│
│ id                      │                                │ id           │
│ user_profile_id         │                                │ category_id  │
│ product_id              │                                │ name         │
│ status                  │                                │ kcal/pro/f/c │
└─────────────────────────┘                                └──────┬───────┘
                                                                  │ belongs_to (N:1)
                                                                  ▼
                                                           ┌──────────────┐
                                                           │ FoodCategory │
                                                           │──────────────│
                                                           │ id           │
                                                           │ name         │
                                                           │ sort_order   │
                                                           └──────────────┘

┌──────────────────┐
│   UserProfile    │
│──────────────────│
│ id               │
└───────┬──────────┘
        │ owns (1:N)
        ▼
┌──────────────────┐
│    MealPlan      │
│──────────────────│
│ id               │
│ user_profile_id  │
│ goal             │
│ status           │
└───────┬──────────┘
        │ contains (1:N)
        ▼
┌──────────────────┐
│      Meal        │
│──────────────────│
│ id               │
│ meal_plan_id     │
│ day_index        │
│ meal_type        │
│ actual_*         │
│ recipe_*         │
└───────┬──────────┘
        │ uses (1:N)
        ▼
┌──────────────────┐        references (N:1)       ┌──────────────┐
│  MealIngredient  │──────────────────────────────▶│   Product    │
│──────────────────│                               │──────────────│
│ id               │                               │ id           │
│ meal_id          │                               │ name         │
│ product_id       │                               │ kcal/pro/f/c │
│ grams            │                               └──────────────┘
└──────────────────┘
```

## Mermaid ERD

```mermaid
erDiagram
  USER_PROFILE ||--o{ USER_PRODUCT_PREFERENCE : has
  PRODUCT ||--o{ USER_PRODUCT_PREFERENCE : selected_as
  FOOD_CATEGORY ||--o{ PRODUCT : contains
  USER_PROFILE ||--o{ MEAL_PLAN : owns
  MEAL_PLAN ||--o{ MEAL : contains
  MEAL ||--o{ MEAL_INGREDIENT : uses
  PRODUCT ||--o{ MEAL_INGREDIENT : referenced_by

  USER_PROFILE {
    uuid id PK
    text display_name
    enum goal
    integer daily_protein_g
    integer daily_fat_g
    integer daily_carbs_g
    integer products_version
    datetime created_at
    datetime updated_at
  }

  FOOD_CATEGORY {
    uuid id PK
    text name
    integer sort_order
    datetime created_at
  }

  PRODUCT {
    uuid id PK
    uuid food_category_id FK
    text name
    text state
    integer kcal_per_100g
    decimal protein_per_100g
    decimal fat_per_100g
    decimal carbs_per_100g
    text note
    boolean is_active
  }

  USER_PRODUCT_PREFERENCE {
    uuid id PK
    uuid user_profile_id FK
    uuid product_id FK
    enum status
    enum source
    datetime created_at
    datetime updated_at
  }

  MEAL_PLAN {
    uuid id PK
    uuid user_profile_id FK
    text title
    enum goal
    date starts_on
    enum status
    text generated_prompt_snapshot
  }

  MEAL {
    uuid id PK
    uuid meal_plan_id FK
    integer day_index
    enum meal_type
    text name
    text description
    integer actual_kcal
    decimal actual_protein_g
    decimal actual_fat_g
    decimal actual_carbs_g
    json recipe_steps
  }

  MEAL_INGREDIENT {
    uuid id PK
    uuid meal_id FK
    uuid product_id FK
    integer grams
    integer sort_order
  }
```
