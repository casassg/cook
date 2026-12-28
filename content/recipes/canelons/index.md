---
date: 2026-12-28T12:00:00-06:00
title: "Sant Esteve Canelons"
description: "Catalan Sant Esteve canelons, two ways: iaia Pepeta's family version (with chicken and eggs in the filling) and chef Nandu Jubany's version (with foie gras), both about 40 canelons."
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
      en: "Nandu Jubany version adapted from [Infobae](https://www.infobae.com/espana/2024/12/24/la-receta-de-canelones-gratinados-del-chef-nandu-jubany-una-delicia-para-disfrutar-el-dia-despues-de-navidad/), original quantities kept as written; Infobae called it 6 generous portions of 4, but the filling weight matches Pepeta's 40 canelons"
      ca: "versió de Nandu Jubany adaptada d'[Infobae](https://www.infobae.com/espana/2024/12/24/la-receta-de-canelones-gratinados-del-chef-nandu-jubany-una-delicia-para-disfrutar-el-dia-despues-de-navidad/), quantitats originals tal com estan escrites; Infobae en deia 6 racions generoses de 4, però el pes del farcit quadra amb els 40 canelons de la Pepeta"
      es: "versión de Nandu Jubany adaptada de [Infobae](https://www.infobae.com/espana/2024/12/24/la-receta-de-canelones-gratinados-del-chef-nandu-jubany-una-delicia-para-disfrutar-el-dia-despues-de-navidad/), cantidades originales tal como están escritas; Infobae lo llamaba 6 raciones generosas de 4, pero el peso del relleno cuadra con los 40 canelones de Pepeta"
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
  - id: milk
    emoji: "🥛"
    amount: 1
    unit: l
    group: bechamel
    item: { en: "milk", ca: "llet", es: "leche" }
    note:
      en: "Pepeta: a splash in the filling, plus the béchamel, which should not be too thick; Nandu Jubany: for the béchamel"
      ca: "Pepeta: un raig al farcit, més la beixamel, que no sigui massa espessa; Nandu Jubany: per a la beixamel"
      es: "Pepeta: un chorro en el relleno, más la bechamel, que no sea demasiado espesa; Nandu Jubany: para la bechamel"
  - id: flour
    emoji: "🌾"
    amount: 50
    unit: g
    group: bechamel
    item: { en: "flour", ca: "farina", es: "harina" }
    note:
      en: "Pepeta: béchamel not too thick; Nandu Jubany: for the roux"
      ca: "Pepeta: beixamel no massa espessa; Nandu Jubany: per al roux"
      es: "Pepeta: bechamel no demasiado espesa; Nandu Jubany: para el roux"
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
    item: { en: "onion", ca: "ceba", es: "cebolla" }
    note:
      en: "Pepeta: a little, in the béchamel; Nandu Jubany: in one piece, to infuse the sauce, strained out at the end"
      ca: "Pepeta: una mica, a la beixamel; Nandu Jubany: en una peça, per infusionar la salsa, es cola al final"
      es: "Pepeta: un poco, en la bechamel; Nandu Jubany: en una pieza, para infusionar la salsa, se cuela al final"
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
  - id: pasta_sheets
    emoji: "🍝"
    amount: 40
    unit: unit
    group: assembly
    item: { en: "canelons pasta sheets", ca: "plaques de pasta per a canelons", es: "placas de pasta para canelones" }
    note:
      en: "Pepeta: square pasta sheets; about 40 canelons either way"
      ca: "Pepeta: pasta quadrada de caneló; uns 40 canelons en totes dues versions"
      es: "Pepeta: pasta cuadrada de canelón; unos 40 canelones en ambas versiones"
  - id: grated_cheese
    emoji: "🧀"
    amount: 0
    unit: as_needed
    group: assembly
    item: { en: "grated cheese", ca: "formatge ratllat", es: "queso rallado" }
    note: { en: "for gratinating", ca: "per gratinar", es: "para gratinar" }
  - id: butter_assembly
    emoji: "🧈"
    amount: 0
    unit: as_needed
    group: assembly
    item: { en: "butter", ca: "mantega", es: "mantequilla" }
    note:
      en: "Nandu Jubany: for greasing the dish; Pepeta: a little on top before grilling"
      ca: "Nandu Jubany: per untar la font; Pepeta: una mica per sobre abans d'enrossir"
      es: "Nandu Jubany: para untar la fuente; Pepeta: un poco por encima antes de gratinar"
---

1. Cook the [beef](i:beef_pepeta), [pork](i:pork_pepeta), [chicken breasts](i:chicken_breasts), [tomatoes](i:tomatoes), [onions](i:onions_pepeta) and [carrot](i:carrot) all together in a [pot](tool:pot). {variant: pepeta}
2. Cut the [pork](i:pork) and the [beef](i:beef) into medium cubes. {variant: nandu_jubany}
3. Heat the [olive oil](i:olive_oil) in a [large pot](tool:pot) and brown the meat over high heat. {variant: nandu_jubany}
4. Pour in the [vi ranci](i:rancid_wine) and let it reduce. {variant: nandu_jubany}
5. Add the chopped [onion](i:onion) and cook for a few minutes. {variant: nandu_jubany}
6. Lower the heat and simmer gently, adding a spoonful of water now and then, until the meat is very tender. {variant: nandu_jubany}
7. Add the cubed [foie gras](i:foie_gras) and cook for a few minutes more. {variant: nandu_jubany}
8. Drain the meat in a [strainer](tool:strainer) set over a bowl, reserving the juices. {variant: nandu_jubany}
9. Grind the cooked meat with a [meat grinder](tool:grinder); for the Pepeta version, use a coarse grind so it does not end up too fine.
10. Put it back in the [pot](tool:pot) and add the [butter](i:butter_filling), a splash of [milk](i:milk) and the whole [eggs](i:eggs), careful if it is hot. {variant: pepeta}
11. Stir everything together until it is moist and tender, and the caneló filling is done. {variant: pepeta}
12. Warm the [milk](i:milk) in a [saucepan](tool:saucepan). {variant: nandu_jubany}
13. Melt the [butter](i:butter_bechamel) in another [saucepan](tool:saucepan) over low heat. {variant: nandu_jubany}
14. Stir in the [flour](i:flour) and cook the roux for 10 minutes, stirring, until smooth and lump-free. {variant: nandu_jubany}
15. Whisk in the hot [milk](i:milk) a little at a time with a [whisk](tool:whisk), until the sauce is smooth. {variant: nandu_jubany}
16. Add the [onion](i:onion_bechamel), the [nutmeg](i:nutmeg) and the [salt](i:bechamel_salt). {variant: nandu_jubany}
17. Simmer the béchamel over low heat for [15 minutes](t:15m). {variant: nandu_jubany}
18. Strain the béchamel through the [strainer](tool:strainer). {variant: nandu_jubany}
19. Mix the ground meat with the reserved juices and a few spoonfuls of béchamel, and season with [salt](i:salt) to taste. {variant: nandu_jubany}
20. Preheat the [oven](tool:oven) to 200 °C. {variant: nandu_jubany}
21. Boil the [pasta sheets](i:pasta_sheets) following the package instructions.
22. Lay the sheets out flat on a clean surface.
23. Butter an [oven dish](tool:baking_dish) with the [butter](i:butter_assembly). {variant: nandu_jubany}
24. Spoon filling onto each sheet and roll it closed.
25. Arrange the canelons in the [oven dish](tool:baking_dish).
26. Make the béchamel with a little [onion](i:onion_bechamel), [flour](i:flour) and [milk](i:milk), better if it is not too thick. {variant: pepeta}
27. Cover the canelons with the béchamel.
28. Scatter the [grated cheese](i:grated_cheese) over the top.
29. Dot a little [butter](i:butter_assembly) over the top. {variant: pepeta}
30. To make ahead, cover and refrigerate for up to 2 days, or freeze before gratinating for up to 3 months.
31. Brown them a little in the [oven](tool:oven) under the grill, top heat only. {variant: pepeta}
32. Gratinate in the [oven](tool:oven) for [15 minutes](t:15m), until the cheese is golden. {variant: nandu_jubany}
