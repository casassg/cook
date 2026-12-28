---
date: 2026-12-28T12:00:00-06:00
title: "Sant Esteve Canelons"
description: "Catalan Sant Esteve canelons, two ways: iaia Pepeta's handwritten family version (about 40 canelons, with brains, chicken and eggs in the filling) and chef Nandu Jubany's version (about 24, with foie gras)."
image: main.webp
categories: [mains]
author: [iaia Pepeta, Nandu Jubany]
portion:
  type: units
  value: 40
  unit: canelons
defaultVariant: pepeta
variants:
  - key: pepeta
    name: { en: "Pepeta version", ca: "Versió Pepeta", es: "Versión Pepeta" }
  - key: nandu_jubany
    name: { en: "Nandu Jubany version", ca: "Versió Nandu Jubany", es: "Versión Nandu Jubany" }
tools:
  - id: pot
    icon: "🍲"
    name: { en: "large pot", ca: "cassola gran", es: "cazuela grande" }
  - id: strainer
    icon: "🧺"
    name: { en: "strainer", ca: "colador", es: "colador" }
  - id: grinder
    icon: "⚙️"
    name: { en: "meat grinder", ca: "picadora de carn", es: "picadora de carne" }
  - id: saucepan
    icon: "🥘"
    name: { en: "saucepan", ca: "cassó", es: "cazo" }
  - id: whisk
    icon: "🌀"
    name: { en: "whisk", ca: "batedor de varetes", es: "varillas" }
  - id: baking_dish
    icon: "🍽️"
    name: { en: "oven dish", ca: "font de forn", es: "fuente de horno" }
  - id: oven
    icon: "🔥"
    name: { en: "oven", ca: "forn", es: "horno" }
groups:
  - key: filling
    name: { en: "Filling", ca: "Farcit", es: "Relleno" }
  - key: bechamel
    name: { en: "Béchamel", ca: "Beixamel", es: "Bechamel" }
  - key: assembly
    name: { en: "Assembly", ca: "Muntatge", es: "Montaje" }
ingredients:
  - id: brains
    emoji: "🧠"
    amount: 2
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "brains", ca: "cervells", es: "sesos" }
    note:
      en: "boil them before adding them to the pot"
      ca: "cal bullir-los abans de posar-los a la cassola"
      es: "hay que hervirlos antes de ponerlos en la cazuela"
  - id: beef_neck
    emoji: "🐄"
    amount: 0.5
    unit: kg
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "beef neck", ca: "carn de vedella del coll", es: "carne de ternera del cuello" }
  - id: pork_neck
    emoji: "🐖"
    amount: 0.5
    unit: kg
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "pork neck", ca: "carn de tocino del coll", es: "carne de cerdo del cuello (tocino)" }
  - id: chicken_breasts
    emoji: "🐔"
    amount: 2
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "chicken breasts", ca: "petxugues de pollastre", es: "pechugas de pollo" }
  - id: streaky_bacon
    emoji: "🥓"
    amount: 1
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "slice of streaky bacon", ca: "tall de cansalada viada", es: "loncha de panceta" }
    note: { en: "optional", ca: "opcional", es: "opcional" }
  - id: tomatoes
    emoji: "🍅"
    amount: 2
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "tomatoes", ca: "tomàquets", es: "tomates" }
  - id: onions_pepeta
    emoji: "🧅"
    amount: 2
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "onions", ca: "cebes", es: "cebollas" }
  - id: carrot
    emoji: "🥕"
    amount: 1
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "carrot", ca: "pastanaga", es: "zanahoria" }
  - id: butter_filling
    emoji: "🧈"
    amount: 100
    unit: g
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
    note:
      en: "about 100 g, to enrich the ground filling"
      ca: "uns 100 g, per amorosir el farcit triturat"
      es: "unos 100 g, para dar jugosidad al relleno triturado"
  - id: milk_filling
    emoji: "🥛"
    amount: 0
    unit: as_needed
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "milk", ca: "llet", es: "leche" }
    note: { en: "a splash", ca: "un raig", es: "un chorro" }
  - id: eggs
    emoji: "🥚"
    amount: 4
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "eggs", ca: "ous", es: "huevos" }
    note:
      en: "whole, whites and all, added off the heat"
      ca: "amb clara i tot, un cop tret del foc"
      es: "con clara y todo, una vez retirado del fuego"
  - id: nutmeg_pepeta
    emoji: "🌰"
    amount: 0
    unit: to_taste
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "nutmeg", ca: "nou moscada", es: "nuez moscada" }
    note: { en: "optional, a little", ca: "opcional, una mica", es: "opcional, un poco" }
  - id: pork
    emoji: "🐖"
    amount: 1
    unit: kg
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "lean pork", ca: "carn magra de porc", es: "carne magra de cerdo" }
    note:
      en: "Nandu Jubany version adapted from [Infobae](https://www.infobae.com/espana/2024/12/24/la-receta-de-canelones-gratinados-del-chef-nandu-jubany-una-delicia-para-disfrutar-el-dia-despues-de-navidad/), makes about 24 canelons"
      ca: "versió de Nandu Jubany adaptada d'[Infobae](https://www.infobae.com/espana/2024/12/24/la-receta-de-canelones-gratinados-del-chef-nandu-jubany-una-delicia-para-disfrutar-el-dia-despues-de-navidad/), en surten uns 24 canelons"
      es: "versión de Nandu Jubany adaptada de [Infobae](https://www.infobae.com/espana/2024/12/24/la-receta-de-canelones-gratinados-del-chef-nandu-jubany-una-delicia-para-disfrutar-el-dia-despues-de-navidad/), salen unos 24 canelones"
  - id: beef
    emoji: "🐄"
    amount: 1
    unit: kg
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "beef", ca: "carn de vedella", es: "carne de ternera" }
  - id: foie_gras
    emoji: "🦆"
    amount: 300
    unit: g
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "fresh duck foie gras", ca: "foie-gras d'ànec fresc", es: "foie-gras de pato fresco" }
  - id: onion
    emoji: "🧅"
    amount: 1
    unit: unit
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "medium onion", ca: "ceba mitjana", es: "cebolla mediana" }
    note: { en: "chopped", ca: "picada", es: "picada" }
  - id: olive_oil
    emoji: "🫒"
    amount: 200
    unit: ml
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "olive oil", ca: "oli d'oliva", es: "aceite de oliva" }
  - id: rancid_wine
    emoji: "🍷"
    amount: 100
    unit: ml
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "vi ranci (Catalan aged wine)", ca: "vi ranci", es: "vino rancio" }
  - id: salt
    amount: 0
    unit: to_taste
    group: filling
    onlyForVariation: [nandu_jubany]
    item: { en: "salt", ca: "sal", es: "sal" }
  - id: onion_bechamel_pepeta
    emoji: "🧅"
    amount: 0
    unit: as_needed
    group: bechamel
    onlyForVariation: [pepeta]
    item: { en: "onion", ca: "ceba", es: "cebolla" }
    note:
      en: "grated, amount not specified in the original"
      ca: "ratllada, quantitat no especificada a l'original"
      es: "rallada, cantidad no especificada en el original"
  - id: butter_bechamel_pepeta
    emoji: "🧈"
    amount: 0
    unit: as_needed
    group: bechamel
    onlyForVariation: [pepeta]
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
    note:
      en: "for cooking the grated onion, amount not specified in the original"
      ca: "per coure la ceba ratllada, quantitat no especificada a l'original"
      es: "para cocer la cebolla rallada, cantidad no especificada en el original"
  - id: flour_pepeta
    emoji: "🌾"
    amount: 0
    unit: as_needed
    group: bechamel
    onlyForVariation: [pepeta]
    item: { en: "flour", ca: "farina", es: "harina" }
    note:
      en: "1 tablespoon per cup of milk"
      ca: "1 cullerada per tassa de llet"
      es: "1 cucharada por taza de leche"
  - id: milk_bechamel_pepeta
    emoji: "🥛"
    amount: 0
    unit: as_needed
    group: bechamel
    onlyForVariation: [pepeta]
    item: { en: "milk", ca: "llet", es: "leche" }
    note:
      en: "1 cup per tablespoon of flour, boiled in the pot where the meat cooked"
      ca: "1 tassa per cullerada de farina, bullida a la cassola on s'ha cuit la carn"
      es: "1 taza por cucharada de harina, hervida en la cazuela donde se ha cocido la carne"
  - id: milk
    emoji: "🥛"
    amount: 1
    unit: l
    group: bechamel
    onlyForVariation: [nandu_jubany]
    item: { en: "milk", ca: "llet", es: "leche" }
  - id: flour
    emoji: "🌾"
    amount: 50
    unit: g
    group: bechamel
    onlyForVariation: [nandu_jubany]
    item: { en: "flour", ca: "farina", es: "harina" }
  - id: butter_bechamel
    emoji: "🧈"
    amount: 50
    unit: g
    group: bechamel
    onlyForVariation: [nandu_jubany]
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
  - id: onion_bechamel
    emoji: "🧅"
    amount: 0.5
    unit: unit
    group: bechamel
    onlyForVariation: [nandu_jubany]
    item: { en: "onion", ca: "ceba", es: "cebolla" }
    note:
      en: "in one piece, to infuse the sauce, strained out at the end"
      ca: "en una peça, per infusionar la salsa, es cola al final"
      es: "en una pieza, para infusionar la salsa, se cuela al final"
  - id: nutmeg
    emoji: "🌰"
    amount: 0
    unit: to_taste
    group: bechamel
    onlyForVariation: [nandu_jubany]
    item: { en: "nutmeg", ca: "nou moscada", es: "nuez moscada" }
  - id: bechamel_salt
    emoji: "🧂"
    amount: 0
    unit: to_taste
    group: bechamel
    onlyForVariation: [nandu_jubany]
    item: { en: "salt", ca: "sal", es: "sal" }
  - id: pasta_sheets_pepeta
    emoji: "🍝"
    amount: 40
    unit: unit
    group: assembly
    onlyForVariation: [pepeta]
    item: { en: "canelons pasta sheets", ca: "plaques de pasta per a canelons", es: "placas de pasta para canelones" }
    note:
      en: "about 40 canelons in the original"
      ca: "uns 40 canelons a l'original"
      es: "unos 40 canelones en el original"
  - id: pasta_sheets
    emoji: "🍝"
    amount: 24
    unit: unit
    group: assembly
    onlyForVariation: [nandu_jubany]
    item: { en: "canelons pasta sheets", ca: "plaques de pasta per a canelons", es: "placas de pasta para canelones" }
    note:
      en: "about 4 per person, adjust as needed"
      ca: "unes 4 per persona, ajusta segons calgui"
      es: "unas 4 por persona, ajusta según haga falta"
  - id: butter_dish
    emoji: "🧈"
    amount: 0
    unit: as_needed
    group: assembly
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
    note: { en: "for greasing the dish", ca: "per untar la font", es: "para untar la fuente" }
  - id: grated_cheese
    emoji: "🧀"
    amount: 0
    unit: as_needed
    group: assembly
    item: { en: "grated cheese", ca: "formatge ratllat", es: "queso rallado" }
    note: { en: "for gratinating", ca: "per gratinar", es: "para gratinar" }
---

1. Boil the [brains](i:brains) before adding them to the [pot](tool:pot). {variant: pepeta}
2. Cook the [beef neck](i:beef_neck), [pork neck](i:pork_neck), [chicken breasts](i:chicken_breasts), [streaky bacon](i:streaky_bacon), [tomatoes](i:tomatoes), [onions](i:onions_pepeta), [carrot](i:carrot) and boiled [brains](i:brains) all together in the [pot](tool:pot), until everything is cooked. {variant: pepeta}
3. Grind everything with a [meat grinder](tool:grinder). {variant: pepeta}
4. Return the ground mixture to the [pot](tool:pot) with the [butter](i:butter_filling) and a splash of [milk](i:milk_filling), so it stays moist and tender. {variant: pepeta}
5. Take the [pot](tool:pot) off the heat and stir in the [eggs](i:eggs), whites and all. {variant: pepeta}
6. Add a little [nutmeg](i:nutmeg_pepeta) if you like. {variant: pepeta}
7. Grate the [onion](i:onion_bechamel_pepeta) and cook it in the [butter](i:butter_bechamel_pepeta) in a [saucepan](tool:saucepan). {variant: pepeta}
8. Boil the [milk](i:milk_bechamel_pepeta) in the [pot](tool:pot) where the meat cooked, once the filling is set aside. {variant: pepeta}
9. Stir the [flour](i:flour_pepeta) into the onion, 1 tablespoon per cup of milk, and let it brown. {variant: pepeta}
10. Pour in the boiling [milk](i:milk_bechamel_pepeta) and stir until the béchamel comes together. {variant: pepeta}
11. Cut the [pork](i:pork) and the [beef](i:beef) into medium cubes. {variant: nandu_jubany}
12. Heat the [olive oil](i:olive_oil) in a [large pot](tool:pot) and brown the meat over high heat. {variant: nandu_jubany}
13. Pour in the [vi ranci](i:rancid_wine) and let it reduce. {variant: nandu_jubany}
14. Add the chopped [onion](i:onion) and cook for a few minutes. {variant: nandu_jubany}
15. Lower the heat and simmer gently, adding a spoonful of water now and then, until the meat is very tender. {variant: nandu_jubany}
16. Add the cubed [foie gras](i:foie_gras) and cook for a few minutes more. {variant: nandu_jubany}
17. Drain the meat in a [strainer](tool:strainer) set over a bowl, reserving the juices. {variant: nandu_jubany}
18. Grind the meat with a [meat grinder](tool:grinder). {variant: nandu_jubany}
19. Warm the [milk](i:milk) in a [saucepan](tool:saucepan). {variant: nandu_jubany}
20. Melt the [butter](i:butter_bechamel) in another [saucepan](tool:saucepan) over low heat. {variant: nandu_jubany}
21. Stir in the [flour](i:flour) and cook the roux for 10 minutes, stirring, until smooth and lump-free. {variant: nandu_jubany}
22. Whisk in the hot [milk](i:milk) a little at a time with a [whisk](tool:whisk), until the sauce is smooth. {variant: nandu_jubany}
23. Add the [onion](i:onion_bechamel), the [nutmeg](i:nutmeg) and the [salt](i:bechamel_salt). {variant: nandu_jubany}
24. Simmer the béchamel over low heat for [15 minutes](t:15m). {variant: nandu_jubany}
25. Strain the béchamel through the [strainer](tool:strainer). {variant: nandu_jubany}
26. Mix the ground meat with the reserved juices and a few spoonfuls of béchamel, and season with [salt](i:salt) to taste. {variant: nandu_jubany}
27. Preheat the [oven](tool:oven) to 200 °C.
28. Boil the [pasta sheets](i:pasta_sheets_pepeta) following the package instructions. {variant: pepeta}
29. Boil the [pasta sheets](i:pasta_sheets) following the package instructions. {variant: nandu_jubany}
30. Lay the sheets out flat on a clean surface.
31. Butter an [oven dish](tool:baking_dish) with the [butter](i:butter_dish).
32. Spoon filling onto each sheet and roll it up.
33. Arrange the canelons in the [oven dish](tool:baking_dish).
34. Cover the canelons with the béchamel.
35. Scatter the [grated cheese](i:grated_cheese) over the top.
36. To make ahead, cover and refrigerate for up to 2 days, or freeze before gratinating for up to 3 months.
37. Gratinate in the [oven](tool:oven) for [15 minutes](t:15m), until the cheese is golden.
