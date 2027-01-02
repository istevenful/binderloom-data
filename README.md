# BinderLoom data

The files that the BinderLoom app downloads. Scripts write them, so changes made here by hand are lost.

## Prices

Market prices of Pokémon, Digimon, One Piece, Riftbound, Weiss Schwarz and Union Arena cards in US dollars, updated once a day. They are TCGplayer's market prices, by way of [TCGCSV](https://tcgcsv.com) (thank you!).

- `<game>.json`: the newest price of each card, for its cheapest finish
- `<game>-was.json`: what cards whose price changed cost 1, 7 and 30 days before
- `<game>-sealed.json`: the names of sealed products, such as booster boxes; their prices are in the other files, under ids that start with `sealed-`
- `<game>/<set>.json`: the price of each finish of a card on each of the listed days

## Card lists, art data and models

`files` holds card lists, what was read from the card pictures (numbers, no pictures), and the models that read descriptions, pictures and photos on a person's own device. Each file is packed with gzip, and its name ends in a code made from its contents.

The description and picture models are OpenAI's [CLIP](https://github.com/openai/CLIP) (MIT licence), made smaller. The Pokémon card list comes from [PokemonTCG/pokemon-tcg-data](https://github.com/PokemonTCG/pokemon-tcg-data), Digimon and One Piece from Bandai's official card lists (the Japanese one too, for the versions of a drawing), Riftbound from [Riftcodex](https://riftcodex.com), and the promos those lists miss, Weiss Schwarz, Union Arena and Japanese Pokémon cards from TCGplayer's product list by way of TCGCSV. The games and their cards belong to their owners; BinderLoom is an unofficial fan project.
