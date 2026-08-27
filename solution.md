---
title: "👩‍🏫 React Basics 05 - Pokédex - Typer les props avec TypeScript - Solution"
description: ""
show_toc: true
parent: "👩‍🏫 React Basics 05 - Pokédex - Typer les props avec TypeScript"
---
Ce que tu devrais avoir dans :

<details markdown="1">
<summary>PokemonCard.tsx</summary>

```jsx
interface PokemonCardProps {
  pokemon: {
    name: string;
    imgSrc?: string;
  };
};

function PokemonCard({ pokemon }: PokemonCardProps) {
  return (
    <figure>
      {pokemon.imgSrc != null ? (
        <img src={pokemon.imgSrc} alt={pokemon.name} />
      ) : (
        <p>???</p>
      )}
      <figcaption>{pokemon.name}</figcaption>
    </figure>
  );
}

export default PokemonCard;
```

</details>