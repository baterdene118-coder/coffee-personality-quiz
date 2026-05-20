# Coffee Personality Quiz — Requirements

## Overview
A "What's Your Coffee Personality?" quiz for Basecamp Coffee's loyalty program.
Users answer 5 pop culture questions and receive a single personality + coffee recommendation.

---

## Personality → Coffee Pairings

| Personality | Coffee | Tagline |
|---|---|---|
| **Bold Adventurer** | Double Espresso | "Та эрч хүчийг хайрладаг" |
| **Cozy Classic** | Medium Roast Drip | "Тайвшрал ямар ч цоморлигт байдаг" |
| **Sweet Enthusiast** | Caramel Latte | "Амьдрал гашуун байх хэрэггүй" |
| **Artisan Snob** | Pour-Over, Single Origin | "Та юу хүсэхээ мэддэг" |

---

## Result Display
**Single recommendation** — show the top personality only.
> "You're a Bold Adventurer! Your coffee: Double Espresso."

---

## Visual Style
**Style 1 — Playful & Colorful**
- Bright gradient background (pink/yellow/teal)
- White card with rounded corners (border-radius: 24px)
- Bold, chunky typography
- Colorful accent elements
- Emoji icons on answer options
- Progress dots at the top

---

## Images
One image per personality result. Saved in `/public/`:

| Personality | File |
|---|---|
| Bold Adventurer | `espresso.jpg` |
| Cozy Classic | `drip-coffee.jpg` |
| Sweet Enthusiast | `caramel-latte.jpg` |
| Artisan Snob | `pour-over.jpg` |

---

## Icons
**Yes** — emoji icons next to each answer option.

---

## Quiz Questions

### Q1: Hogwarts-д ямар факультетт элсэх вэ?
| Answer | Icon | Personality |
|---|---|---|
| Gryffindor — эр зориг, адал явдал | 🦁 | Bold Adventurer |
| Hufflepuff — найрсаг, тайван | 🦡 | Cozy Classic |
| Slytherin — амт, нарийн сонголт | 🐍 | Sweet Enthusiast |
| Ravenclaw — мэдлэг, нарийн ялгаа | 🦅 | Artisan Snob |

### Q2: Netflix-д ямар цувралыг хамгийн түрүүнд нээдэг вэ?
| Answer | Icon | Personality |
|---|---|---|
| Action/Thriller — хурдан темп | 💥 | Bold Adventurer |
| Cozy drama / Feel-good | 🏡 | Cozy Classic |
| Rom-com / Reality show | 💕 | Sweet Enthusiast |
| Documentary / Art-house кино | 🎭 | Artisan Snob |

### Q3: Баасан оройн хоол хаана идэх вэ?
| Answer | Icon | Personality |
|---|---|---|
| Шинэ газарт очиж турших | 🏕️ | Bold Adventurer |
| Гэртээ дуртай хоолоо хийх | 🏠 | Cozy Classic |
| Амттан, десерт голлосон газар | 🧁 | Sweet Enthusiast |
| Шеф тогооч удирддаг, бага суудалтай ресторан | 🍽️ | Artisan Snob |

### Q4: Аялалын хэв маяг?
| Answer | Icon | Personality |
|---|---|---|
| Backpack, аяны маршрут байхгүй | 🎒 | Bold Adventurer |
| Airbnb, нэг газарт удаан байж амрах | 🏡 | Cozy Classic |
| Shopping, хоол, инстаграмд зохих газрууд | 🛍️ | Sweet Enthusiast |
| Гарын авлагатай, нарийн судалсан, музей-gallery | 🗺️ | Artisan Snob |

### Q5: Та ямар кино баатартай адил санагддаг вэ?
| Answer | Icon | Personality |
|---|---|---|
| Indiana Jones — туршилт дуртай, айдасгүй | ⚡ | Bold Adventurer |
| Paddington Bear — дулаан зүрхтэй, тайван | 🧸 | Cozy Classic |
| Elle Woods (Legally Blonde) — оч задгай, хөгжилтэй | ✨ | Sweet Enthusiast |
| Sherlock Holmes — нарийн ажиглагч, онцгой амт | 🔍 | Artisan Snob |

---

## Logic
- Each answer maps to one personality
- At the end, tally which personality was selected most
- Show that personality + its coffee recommendation + its image
- Tie-breaker: show the first personality in the order above

---

*Created: May 2026 | Basecamp Coffee Loyalty Program*
