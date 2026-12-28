# Guia de Mindustry Logic (MLog) — versão auditada

> Sintaxe conferida contra o código do jogo (`Anuken/Mindustry`, commit 40da0047, 2026-12-21): registro de statements, enums e parser. Substitui o guia histórico (`legacy-guide.md`), que permanece no repositório apenas como registro. Exemplos aqui seguem a sintaxe real; comportamento em combate continua exigindo teste no jogo, conforme `validation.md`.

## 1. O que é

MLog é a linguagem dos processadores do Mindustry: uma instrução por linha, estilo assembly. O programa **roda em laço por construção** — ao passar da última linha, volta à primeira. Não há funções nem pilha; há variáveis, saltos e o contador `@counter`.

Limites que importam: **1.000 instruções** por programa; velocidade por processador — micro **2**, lógico **8**, hiper **25** instruções por tick (o hiper consome cryofluid); alcance de link — micro 10, lógico 22, hiper 42 blocos.

## 2. Valores e variáveis

Uma variável guarda **número** (decimal) ou **objeto** (bloco, unidade, conteúdo, texto). Não há int/float/bool separados: booleano é número, 0 é falso e qualquer outro valor é verdadeiro. `true` = 1, `false` = 0, `null` = ausência de objeto.

Variável nasce no primeiro uso: `set x 10`. Erro de alvo ou propriedade não derruba o processador: vira `null`, 0 ou NaN, e o programa segue. Por isso, checar `null` antes de usar é obrigação, não estilo.

### Constantes `@`

Todo conteúdo do jogo (e de mods) vira constante automática: `@copper`, `@flare`, `@thorium-reactor`, itens, líquidos, blocos, unidades, status, cores, sons, times. Variáveis do processador:

| Constante | Significado |
| :--- | :--- |
| `@this` | O próprio processador |
| `@thisx`, `@thisy` | Coordenadas do processador |
| `@counter` | Linha atual (escrever nele = saltar) |
| `@ipt` | Instruções por tick deste processador |
| `@links` | Quantidade de blocos linkados |
| `@unit` | Unidade vinculada pelo `ubind` |
| `@tick` | Ticks desde o início do mapa (60/s) |
| `@time` | Milissegundos desde o início do mapa (não é relógio real) |
| `@mapw`, `@maph` | Tamanho do mapa em blocos |
| `@pi`, `@e` | Constantes matemáticas |

## 3. Fluxo

```
jump destino condição a b
```

Salta se a condição for verdadeira. Destino é número de linha (começa em **zero**) ou **rótulo**: uma linha `loop:` marca o ponto e `jump loop always 0 0` salta para ela. Rótulo elimina erro de numeração ao editar. Comentários com `#` funcionam, na linha inteira ou no fim dela.

- `end` — volta à linha 0.
- `stop` — trava o contador nesta instrução (processador parado até editar).
- `wait segundos` — espera sem gastar instruções; bom para aliviar laços de espera.
- `jump -1 ...` — nunca salta (jump sem destino no editor visual).

Condições: `equal`, `notEqual`, `lessThan`, `lessThanEq`, `greaterThan`, `greaterThanEq`, `strictEqual`, `always`.

## 4. Matemática: `op`

```
op operação resultado a b
```

Operações: `add sub mul div idiv mod emod pow`, comparações (`equal notEqual lessThan lessThanEq greaterThan greaterThanEq strictEqual`), `land` (e lógico), bitwise `and or xor not shl shr ushr`, e funções `max min angle angleDiff len noise abs sign log logn log10 floor ceil round sqrt rand sin cos tan asin acos atan` (trigonometria em **graus**).

Detalhes: `equal` numérico tem tolerância pequena; `idiv` arredonda para baixo; `emod` sempre devolve resto positivo; `select resultado condição a b valorSeVerdadeiro valorSeFalso` escolhe entre dois valores sem salto.

## 5. Blocos linkados

Link é pelo nome automático (`turret1`, `cell1`, `message1`) ou por índice:

```
getlink bloco 0
sensor vida bloco @health
control shootp turret1 alvo 1
control enabled conveyor1 0
control config unloader1 @copper
```

`control tipo alvo parâmetros` — o **tipo vem primeiro**. Tipos: `enabled`, `shoot x y atirar`, `shootp unidade atirar`, `config valor`, `color valor`.

Sensores (`sensor resultado alvo @propriedade`) mais usados: `@health @maxHealth @x @y @type @team @dead @range @totalItems @itemCapacity @totalLiquids @liquidCapacity @totalPower @powerNetStored @powerNetIn @powerNetOut @ammo @ammoCapacity @heat @efficiency @progress @rotation @speed @shield @armor @flag @controlled @controller @name @id`. Não existem `@liquid` nem `@power`.

### Radar

```
radar enemy any any distance turret1 1 alvo
```

`radar filtro1 filtro2 filtro3 ordem fonte sentido resultado`. Filtros: `any enemy ally player attacker flying boss ground` (combinam com E). Ordem: `distance health shield armor maxHealth`. Sentido 1 = maior valor da métrica — para `distance`, a métrica é distância negativa, então 1 = **mais perto**; 0 = mais longe. Sem alvo, resultado é `null`. O radar tem cache temporal: pode devolver alvo de poucos ticks atrás, então confira `@dead` antes de atirar.

## 6. Memória e conversa entre processadores

Célula (64 posições) e banco (512) guardam número ou objeto por índice:

```
write valor cell1 0
read resultado cell1 0
```

O mesmo `read`/`write` conversa **direto com outro processador**, usando o nome da variável entre aspas como endereço:

```
write 1 processor1 "comando"
read estado processor1 "estado"
```

Regras: precisa estar linkado, mesmo time; a variável precisa existir no código do outro (escrever em variável inexistente não faz nada); constante e link são protegidos — mas ler o nome de um link do outro processador devolve aquele bloco. Não há fila nem trava: use protocolo de mão dupla (comando/estado) para não sobrescrever no meio.

## 7. Texto e desenho

```
print "Itens: "
print total
printflush message1
```

`print` acumula no buffer; `printflush` envia e limpa. Para display gráfico, `draw tipo x y p1 p2 p3 p4` acumula e `drawflush display1` renderiza. Tipos: `clear`, `color`, `stroke`, `line`, `rect`, `lineRect`, `poly`, `linePoly`, `triangle`, `image`. Confira a ordem dos parâmetros de cada tipo no editor visual antes de colar — ela não é intuitiva.

## 8. Unidades

```
ubind @mono
ucontrol move 100 150 0 0 0
uradar enemy ground any distance 0 1 alvo
ulocate ore core true @copper ox oy found build
```

- `ubind @tipo` vincula a próxima unidade do tipo em **rodízio** — é assim que um processador comanda várias: cada volta do laço pega a seguinte e repete as ordens. `@unit` é a vinculada; sem unidade disponível, `@unit` é `null`.
- `ucontrol tipo p1 p2 p3 p4 p5`: `idle`, `stop`, `move x y`, `approach x y raio`, `pathfind x y`, `autoPathfind`, `boost ligar`, `target x y atirar`, `targetp unidade atirar`, `itemDrop destino quantidade`, `itemTake fonte item quantidade`, `payDrop`, `payTake`, `payEnter`, `mine x y`, `flag valor`, `build x y bloco rotação config`, `deconstruct x y`, `getBlock x y tipo building floor`, `within x y raio resultado`, `unbind`.
- `uradar` é o radar a partir da unidade vinculada (a "fonte" é 0).
- `ulocate tipo flag inimigo minério outX outY outFound outBuild`: tipos `ore`, `building`, `spawn`, `damaged`; para `building`, a flag diz o que procurar (`core`, `storage`, `generator`, `turret`, `factory`, `repair`, `rally`, `reactor`).
- **Timer de 10 segundos**: se o processador parar de dar ordens, a unidade volta para a IA normal. Laço de comando precisa ser contínuo.
- `flag` numérica serve como trava entre controladores: marque as suas unidades e ignore as marcadas por outro.

## 9. Processador de mundo (privilegiado)

Só em mapa/editor, nunca em processador comum. Comandos reais incluem:

```
getblock block resultado x y
setblock block @thorium-reactor x y @sharded 0
spawn @dagger x y 90 @crux resultado true
status @status-burning unidade 10
spawnwave x y false
explosion @crux x y raio dano true true false true
cutscene pan x y 0.06 0
```

E ainda: `fetch`, `setrule`, `message`, `effect`, `weathersense`, `weatherset`, `setrate`, `sync`, `clientdata`, `getflag`, `setflag`, `setprop`, `playsound`, `playmusic`, `setmarker`, `makemarker`, `query`, `bullet`, `localeprint`. Camadas de `getblock`/`setblock`: `floor`, `ore`, `block`, `building`.

## 10. Exemplos corrigidos

### Torre que atira no inimigo mais perto

```mlog
radar enemy any any distance turret1 1 alvo
jump semAlvo equal alvo null
sensor morto alvo @dead
jump semAlvo equal morto 1
control shootp turret1 alvo 1 0 0
jump fim always 0 0
semAlvo:
control shoot turret1 0 0 0 0
fim:
```

### Mono minerando cobre e descarregando no núcleo

```mlog
ubind @mono
jump fim equal @unit null
ulocate ore core true @copper ox oy found build
jump fim equal found 0
ucontrol mine ox oy 0 0 0
sensor itens @unit @totalItems
sensor cap @unit @itemCapacity
jump volta lessThan cap itens
jump volta equal itens cap
jump fim always 0 0
volta:
ulocate building core false @copper cx cy found core
ucontrol approach cx cy 5 0 0
ucontrol within cx cy 5 chegou
jump volta equal chegou 0
ucontrol itemDrop core 0 0 0 0
fim:
```

Observação honesta: sintaxe conferida no código; comportamento (alcance de mineração, distância de descarga) só o teste no jogo confirma, como manda o procedimento de validação deste repositório.

## 11. Boas práticas que o código sustenta

- Cheque `null` e `@dead` antes de sensor e tiro — erro vira null em silêncio.
- Use rótulos em vez de número de linha quando o programa cresce.
- Um processador por tarefa; compartilhe alvo/estado por célula ou variável de processador com protocolo.
- Respeite o ipt: laço de espera com `wait` curto em vez de girar à toa.
- Marque unidades com `flag` para não disputar com outro controlador.
