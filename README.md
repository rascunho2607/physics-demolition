# 🏗️ Physics Demolition Arena

Um simulador interativo de destruição física baseado no motor **Planck.js** (Box2D), onde você pode construir estruturas complexas e testar diferentes armas de demolição em tempo real.

![Demo]([https://img.shields.io/badge/demo-online-green](https://rascunho2607.github.io/physics-demolition/)) ![Physics](https://img.shields.io/badge/physics-planck.js-blue)

## 🎮 Funcionalidades

### 🏗️ Sistema de Construção
- **10 estruturas pré-definidas**: Prédios, pontes, torres, pirâmides, castelos e mais
- **6 materiais diferentes**: Madeira, pedra, tijolo, metal, vidro e concreto
- **Joints realistas**: Conexões de solda e distância com propriedades físicas
- **Modo construção**: Crie suas próprias estruturas com cliques do mouse

### 💥 Arsenal de Destruição
- **8 armas únicas**:
  - 💣 Bola de Canhão
  - ⚫ Bola Pesada 
  - 💥 Explosivo
  - 🎆 Cluster
  - ⚡ Laser
  - 🏗️ Bola Demolição
  - 🏀 Bola Elástica
  - 🎯 Projétil Perfurante

### ⚙️ Física Avançada
- Motor Planck.js (Box2D) com escala 30px = 1m
- Gravidade realista e amortecimento
- Dano progressivo com barras de vida visuais
- Stress em joints que podem quebrar sob força excessiva
- Sistema de partículas para efeitos de destruição

## 🚀 Como Usar

### Controles
- **🖱️ Clique** - Atirar (modo destruição) / Adicionar bloco (modo construção)
- **🔢 Teclas 1-8** - Trocar arma rapidamente
- **⌨️ B** - Alternar modo construção
- **⌨️ R** - Remover bloco sob o cursor
- **⌨️ Espaço** - Reset rápido da cena
- **🖱️ Botão direito** - Remover bloco específico

### Interface
- **Painel esquerdo**: Canvas com física em tempo real
- **Painel direito**: Controles, estatísticas e seleção de armas
- **Instruções**: Guia rápido sempre visível
- **Estatísticas**: Contagem de blocos, joints destruídos e pontuação

## 🛠️ Tecnologias

- **Planck.js**: Motor físico 2D leve e eficiente (port do Box2D)
- **HTML5 Canvas**: Renderização otimizada
- **CSS3**: Interface responsiva com gradientes e efeitos
- **JavaScript ES6+**: Lógica de jogo modular

## 📁 Estrutura do Código

```
physics-demolition/
├── index.html          # Interface completa
├── (embutidos)         # Todos os recursos em único arquivo
│   ├── CSS completo    # Estilos responsivos
│   ├── JavaScript      # Lógica de física e jogo
│   └── Configurações   # Materiais, armas, construções
```

## 🎯 Construções Disponíveis

1. **🏢 Prédio** - Estrutura de 8 andares com núcleo central
2. **🌉 Ponte** - Ponte suspensa com cabos de sustentação
3. **🗼 Torre** - Torre alta com base alargada
4. **🔺 Pirâmide** - Estrutura egípcia com camadas
5. **🏰 Castelo** - Fortificação medieval com muralhas
6. **🏙️ Arranha-céu** - Edifício alto com núcleo de metal
7. **⛩️ Fortaleza** - Base fortificada com torres de canto
8. **🏛️ Domo** - Estrutura circular com cúpula
9. **🌁 Arco Romano** - Arco semicircular clássico
10. **🌉 Ponte Suspensa** - Ponte com torres altas e cabos

## 🔧 Propriedades dos Materiais

| Material | Densidade | Fricção | Elasticidade | Saúde | Cor |
|----------|-----------|---------|--------------|-------|-----|
| Madeira  | 0.6       | 0.8     | 0.1          | 50    | Marrom |
| Pedra    | 2.0       | 0.9     | 0.05         | 100   | Cinza |
| Tijolo   | 1.5       | 0.85    | 0.08         | 80    | Vermelho |
| Metal    | 3.0       | 0.7     | 0.15         | 150   | Prata |
| Vidro    | 0.4       | 0.3     | 0.3          | 20    | Azul claro |
| Concreto | 2.5       | 0.95    | 0.03         | 120   | Cinza escuro |

## 🎨 Personalização

### Criando Novas Armas
Adicione no objeto `WEAPONS`:
```javascript
novaArma: {
    name: 'Nome da Arma',
    damage: 50,
    radius: 0.5,
    speed: 12,
    color: '#hexcolor',
    density: 3.0,
    restitution: 0.4,
    cooldown: 1000
}
```

### Adicionando Materiais
Estenda o objeto `MATERIALS`:
```javascript
novoMaterial: {
    name: 'Nome do Material',
    color: '#hexcolor',
    density: 1.0,
    friction: 0.8,
    restitution: 0.2,
    health: 75
}
```

## 🌐 Compatibilidade

- ✅ Navegadores modernos (Chrome 90+, Firefox 88+, Edge 90+)
- ✅ Responsivo para desktop e tablet
- ✅ Funciona offline após carregamento
- ✅ Performance otimizada para 60 FPS

## 📊 Estatísticas em Tempo Real

- **Blocos ativos**: Contagem de blocos na cena
- **Joints ativos**: Conexões entre blocos
- **Blocos destruídos**: Total demolido
- **Pontuação**: Baseada na destruição

## 🔍 Detalhes Técnicos

### Loop de Física
```javascript
// Passo de física fixo a 60 FPS
const TIME_STEP = 1/60;
world.step(TIME_STEP, 8, 3); // (dt, velocityIterations, positionIterations)
```

### Sistema de Dano
- Dano aplicado baseado na força do impacto
- Saúde dos blocos visível por barras coloridas
- Efeito de destruição em cascata através de joints

### Otimizações
- Corpos marcados como `bullet` para projéteis rápidos
- Destruição eficiente de corpos e joints
- Pool de partículas reutilizável

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🙏 Agradecimentos

- **Planck.js** por fornecer um motor físico 2D excelente
- **Box2D** pela física robusta
- **Todos os contribuidores** que testaram e sugeriram melhorias

---

**Dica**: Experimente construir uma estrutura complexa e depois testar diferentes armas para ver como cada uma se comporta contra diferentes materiais! 🎯

*Desenvolvido com ❤️ para entusiastas de física e jogos*
