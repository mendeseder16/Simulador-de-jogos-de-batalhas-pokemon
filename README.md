# Simulador-de-jogos-de-batalhas-pokemon


Para criar um token NFT no padrão ERC-721 que simula um jogo de batalhas entre Pokémons usando Solidity, siga os passos abaixo, onde descreveremos a estrutura básica do contrato inteligente e as funcionalidades essenciais.

# Estrutura Básica do Contrato

1. Importações e Declarações
   - Iniciaremos importando as bibliotecas necessárias para implementar o padrão ERC-721.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract PokemonBattleNFT is ERC721 {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIdCounter;

    struct Pokemon {
        string name;
        uint256 level;
        uint256 attack;
        uint256 defense;
    }

    mapping(uint256 => Pokemon) public pokemons;

    constructor() ERC721("PokemonBattle", "PKBNFT") {}

    function createPokemon(string memory name, uint256 level, uint256 attack, uint256 defense) public {
        uint256 tokenId = _tokenIdCounter.current();
        _tokenIdCounter.increment();
        _mint(msg.sender, tokenId);
        pokemons[tokenId] = Pokemon(name, level, attack, defense);
    }
}
```

# Funcionalidades do Contrato

2. Criar Pokémons
   - A função `createPokemon` permite que os jogadores criem novos Pokémons com atributos específicos.

3. Atributos do Pokémon
   - Cada Pokémon tem um nome, nível, ataque e defesa, armazenados no mapeamento `pokemons`.

# Função de Batalha

Para adicionar a mecânica de batalha, podemos implementar uma função que permita que dois Pokémons lutem entre si com base em seus atributos.

```solidity
function battle(uint256 tokenId1, uint256 tokenId2) public view returns (string memory) {
    Pokemon memory pokemon1 = pokemons[tokenId1];
    Pokemon memory pokemon2 = pokemons[tokenId2];

    uint256 score1 = pokemon1.attack + pokemon1.level;
    uint256 score2 = pokemon2.attack + pokemon2.level;

    if (score1 > score2) {
        return string(abi.encodePacked(pokemon1.name, " wins!"));
    } else if (score1 < score2) {
        return string(abi.encodePacked(pokemon2.name, " wins!"));
    } else {
        return "It's a tie!";
    }
}
```

# Explicação da Batalha

1. Função de Batalha
   - A função `battle` aceita dois IDs de tokens e calcula os scores de cada Pokémon. O Pokémon com o maior score vence a batalha.

# Resumo

Esse é um exemplo básico de como criar um token NFT no padrão ERC-721 que representa Pokémons e inclui uma funcionalidade de batalha. 

# Próximos Passos

- Implementar Eventos: Para registrar criações de Pokémons e resultados de batalhas.
- Proteger Funções: Controlar quem pode criar Pokémons ou chamar a função de batalha.
- Melhorias: Adicionar níveis de raridade, habilidades especiais e economia in-game com o uso de outros tokens.

Com isso, você pode expandir e adaptar o contrato conforme a necessidade do seu jogo de batalhas Pokémon!
