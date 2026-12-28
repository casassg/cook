---
date: 2026-12-28T12:00:00-06:00
title: "Sant Esteve Canelons"
description: "Catalan Sant Esteve canelons, two ways: iaia Pepeta's family version (about 40 canelons, with chicken and eggs in the filling) and chef Nandu Jubany's version (about 24, with foie gras)."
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
  - id: beef_pepeta
    emoji: "🐄"
    amount: 0.5
    unit: kg
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "beef", ca: "carn de vedella", es: "carne de ternera" }
  - id: pork_pepeta
    emoji: "🐖"
    amount: 0.5
    unit: kg
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "pork", ca: "carn de porc", es: "carne de cerdo" }
  - id: chicken_breasts
    emoji: "🐔"
    amount: 2
    unit: unit
    group: filling
    onlyForVariation: [pepeta]
    item: { en: "chicken breasts", ca: "petxugues de pollastre", es: "pechugas de pollo" }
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
      en: "to enrich the ground filling"
      ca: "per amorosir el farcit triturat"
      es: "para dar jugosidad al relleno triturado"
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
      en: "whole, careful if the filling is hot"
      ca: "sencers, compte si fa calor"
      es: "enteros, cuidado si está caliente"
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
      en: "a little"
      ca: "una mica"
      es: "un poco"
  - id: flour_pepeta
    emoji: "🌾"
    amount: 0
    unit: as_needed
    group: bechamel
    onlyForVariation: [pepeta]
    item: { en: "flour", ca: "farina", es: "harina" }
    note:
      en: "for a béchamel that is not too thick"
      ca: "per a una beixamel que no sigui massa espessa"
      es: "para una bechamel que no sea demasiado espesa"
  - id: milk_bechamel_pepeta
    emoji: "🥛"
    amount: 0
    unit: as_needed
    group: bechamel
    onlyForVariation: [pepeta]
    item: { en: "milk", ca: "llet", es: "leche" }
    note:
      en: "for a béchamel that is not too thick"
      ca: "per a una beixamel que no sigui massa espessa"
      es: "para una bechamel que no sea demasiado espesa"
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
    item: { en: "square canelons pasta sheets", ca: "pasta quadrada de caneló", es: "pasta cuadrada de canelón" }
    note:
      en: "about 40 canelons"
      ca: "uns 40 canelons"
      es: "unos 40 canelones"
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
    onlyForVariation: [nandu_jubany]
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
    note: { en: "for greasing the dish", ca: "per untar la font", es: "para untar la fuente" }
  - id: grated_cheese
    emoji: "🧀"
    amount: 0
    unit: as_needed
    group: assembly
    item: { en: "grated cheese", ca: "formatge ratllat", es: "queso rallado" }
    note: { en: "for gratinating", ca: "per gratinar", es: "para gratinar" }
  - id: butter_top_pepeta
    emoji: "🧈"
    amount: 0
    unit: as_needed
    group: assembly
    onlyForVariation: [pepeta]
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
    note:
      en: "a little, on top before grilling"
      ca: "una mica, per sobre abans d'enrossir"
      es: "un poco, por encima antes de gratinar"
---

1. Cook the [beef](i:beef_pepeta), [pork](i:pork_pepeta), [chicken breasts](i:chicken_breasts), [tomatoes](i:tomatoes), [onions](i:onions_pepeta) and [carrot](i:carrot) all together in a [pot](tool:pot). {variant: pepeta}
2. Once cooked, grind it with a [meat grinder](tool:grinder), using a coarse grind so it does not end up too fine. {variant: pepeta}
3. Put it back in the [pot](tool:pot) and add the [butter](i:butter_filling), a splash of [milk](i:milk_filling) and the whole [eggs](i:eggs), careful if it is hot. {variant: pepeta}
4. Stir everything together until it is moist and tender, and the caneló filling is done. {variant: pepeta}
5. Cut the [pork](i:pork) and the [beef](i:beef) into medium cubes. {variant: nandu_jubany}
6. Heat the [olive oil](i:olive_oil) in a [large pot](tool:pot) and brown the meat over high heat. {variant: nandu_jubany}
7. Pour in the [vi ranci](i:rancid_wine) and let it reduce. {variant: nandu_jubany}
8. Add the chopped [onion](i:onion) and cook for a few minutes. {variant: nandu_jubany}
9. Lower the heat and simmer gently, adding a spoonful of water now and then, until the meat is very tender. {variant: nandu_jubany}
10. Add the cubed [foie gras](i:foie_gras) and cook for a few minutes more. {variant: nandu_jubany}
11. Drain the meat in a [strainer](tool:strainer) set over a bowl, reserving the juices. {variant: nandu_jubany}
12. Grind the meat with a [meat grinder](tool:grinder). {variant: nandu_jubany}
13. Warm the [milk](i:milk) in a [saucepan](tool:saucepan). {variant: nandu_jubany}
14. Melt the [butter](i:butter_bechamel) in another [saucepan](tool:saucepan) over low heat. {variant: nandu_jubany}
15. Stir in the [flour](i:flour) and cook the roux for 10 minutes, stirring, until smooth and lump-free. {variant: nandu_jubany}
16. Whisk in the hot [milk](i:milk) a little at a time with a [whisk](tool:whisk), until the sauce is smooth. {variant: nandu_jubany}
17. Add the [onion](i:onion_bechamel), the [nutmeg](i:nutmeg) and the [salt](i:bechamel_salt). {variant: nandu_jubany}
18. Simmer the béchamel over low heat for [15 minutes](t:15m). {variant: nandu_jubany}
19. Strain the béchamel through the [strainer](tool:strainer). {variant: nandu_jubany}
20. Mix the ground meat with the reserved juices and a few spoonfuls of béchamel, and season with [salt](i:salt) to taste. {variant: nandu_jubany}
21. Preheat the [oven](tool:oven) to 200 °C. {variant: nandu_jubany}
22. Boil the square [pasta sheets](i:pasta_sheets_pepeta) and fill and close the canelons one by one. {variant: pepeta}
23. Boil the [pasta sheets](i:pasta_sheets) following the package instructions. {variant: nandu_jubany}
24. Lay the sheets out flat on a clean surface. {variant: nandu_jubany}
25. Butter an [oven dish](tool:baking_dish) with the [butter](i:butter_dish). {variant: nandu_jubany}
26. Spoon filling onto each sheet and roll it up. {variant: nandu_jubany}
27. Arrange the canelons in the [oven dish](tool:baking_dish).
28. Make the béchamel with a little [onion](i:onion_bechamel_pepeta), [flour](i:flour_pepeta) and [milk](i:milk_bechamel_pepeta), better if it is not too thick. {variant: pepeta}
29. Cover the canelons with the béchamel.
30. Scatter the [grated cheese](i:grated_cheese) over the top.
31. Dot a little [butter](i:butter_top_pepeta) over the top. {variant: pepeta}
32. To make ahead, cover and refrigerate for up to 2 days, or freeze before gratinating for up to 3 months.
33. Brown them a little in the [oven](tool:oven) under the grill, top heat only. {variant: pepeta}
34. Gratinate in the [oven](tool:oven) for [15 minutes](t:15m), until the cheese is golden. {variant: nandu_jubany}
