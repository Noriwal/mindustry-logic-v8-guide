# Auditoria do guia histórico — seção por seção

Base: `docs/legacy-guide.md` do repositório `Noriwal/mindustry-logic-v8-guide` (commit 8f105c8) contra o código de `Anuken/Mindustry` (commit 40da0047, 2026-12-21). Sintaxe conferida no registro de statements (`LStatements.java`, 55 comandos), enums `LAccess`, `LUnitControl`, `LogicOp`, `RadarTarget`, `RadarSort`, `LLocate`, `TileLayer` e no parser (`LParser.java`).

Legenda: ✅ correto · ⚠️ impreciso · ❌ errado (quebra ao colar ou afirma fato falso)

## Seção 1 — Introdução
- ⚠️ "V8 trouxe atualizações significativas no comando de unidades e introdução dos World Processors" — world processor e controle de unidades são anteriores à V8. A V8 mexeu em outras frentes (comando por stances, campanha). Corrigir a atribuição.

## Seção 2.1 — Tipos de dados
- ❌ int/float/bool separados não existem. Variável guarda **número** (double) ou **objeto**; booleano é número (0 = falso, ≠0 = verdadeiro; `true`/`false` são constantes 1/0).
- ✅ null, objeto (bloco/unidade) e conteúdo (`@copper`) existem como descrito.

## Seção 2.2 — Variáveis
- ✅ Declaração implícita no primeiro uso.

## Seção 2.3 — Variáveis `@`
- ❌ `@time`: não é timestamp UNIX; é milissegundos desde o início do mapa (tick ÷ 60 × 1000).
- ⚠️ Faltam `@this` como bloco (ok), e úteis: `@ipt` existe ✅, `@links` ✅, `@counter` ✅, `@unit` ✅, `@mapw/@maph` ✅, `@pi/@e` ✅. Faltam mencionar `@tick` ✅ (existe) e que todo conteúdo vira constante `@nome` automaticamente.

## Seção 2.4 — `op`
- ✅ Sintaxe `op operação resultado a b` e exemplos básicos.
- ⚠️ `and`/`or`/`xor` são **bitwise**; o "e" lógico é `land`. Faltam operações reais: `emod`, `lessThanEq`, `greaterThanEq`, `ushr`, `not`, `angle`, `angleDiff`, `len`, `noise`, `sign`, `log`, `logn`, `log10`, `floor`, `ceil`, `round`, `rand`, `asin`, `acos`, `atan`.
- ⚠️ `equal` numérico tem tolerância (diferença < 0,000001); `strictEqual` compara tipo e valor.

## Seção 2.5 — Sensores
- ✅ `@health`, `@maxHealth`, `@x`, `@y`, `@type`, `@totalItems`, `@itemCapacity`, `@powerNetStored`, `@heat`, `@efficiency`, `@rotation`, `@dead` existem.
- ⚠️ `@enabled` é controlável e também sensível (parâmetro único), mas o uso principal é via `control`.
- ❌ Na seção 3.1: `@liquid` e `@power` **não existem** (retornam null em silêncio). Reais: `@totalLiquids`, `@totalPower`, `@ammo`.

## Seção 2.6 — Fluxo
- ✅ `jump destino condição a b`, `end` reinicia, `stop` trava, `wait` em segundos.
- ⚠️ Falta: programa **volta ao início sozinho** ao passar da última linha; rótulos (`loop:`) e comentários (`#`) são suportados pelo parser; `jump -1` nunca salta.

## Seção 3.1 — Blocos e torres
- ✅ `getlink resultado índice`, `sensor resultado alvo @propriedade`.
- ❌ `control`: ordem invertida no guia. Real: `control tipo alvo p1 p2 p3 p4` — ex.: `control shoot turret1 100 200 1`, `control shootp turret1 alvo 1`, `control enabled conveyor1 0`, `control config unloader1 @copper`.
- ❌ `radar`: descrição omite o bloco-fonte. Real: `radar filtro1 filtro2 filtro3 ordem fonte ordemSentido resultado`. Filtros reais incluem `player` (faltou) e não incluem `neutral` (não existe). Ordens: `distance`, `health`, `shield`, `armor`, `maxHealth` ✅. Sentido: 1 = maior valor da métrica (para `distance`, a métrica é distância negativa, logo 1 = mais perto).

## Seção 3.2 — Print
- ✅ `print` acumula, `printflush message1` envia. (Texto da seção está truncado no original: "Exemplo: `print" cortado.)

## Seção 3.3 — Draw
- ⚠️ `draw` real: `draw tipo x y p1 p2 p3 p4`, com tipos como `clear`, `color`, `stroke`, `line`, `rect`, `lineRect`, `poly`, `linePoly`, `triangle`, `image`. Os exemplos do guia usam outra ordem de parâmetros (ex.: `draw clear 0 0 0 255` põe a cor onde vão x/y). Conferir cada um antes de manter.
- ✅ `drawflush display1` renderiza o buffer.

## Seção 4 — Unidades
- ❌ Nomes: `ubind`, `ucontrol`, `uradar`, `ulocate` (uma palavra só).
- ⚠️ `ucontrol` real: `ucontrol tipo p1 p2 p3 p4 p5`. Tipos reais: `idle`, `stop`, `move`, `approach`, `pathfind`, `autoPathfind`, `boost`, `target`, `targetp`, `itemDrop`, `itemTake`, `payDrop`, `payTake`, `payEnter`, `mine`, `flag`, `build`, `deconstruct`, `getBlock`, `within`, `unbind`. Faltaram vários; `within x y raio resultado` grava em variável (não "retorna" para `set`).
- ❌ `ulocate`: real é `ulocate tipo flag inimigo minério outX outY outFound outBuild` — 8 parâmetros, não 5. Tipos: `ore`, `building`, `spawn`, `damaged` ✅.
- ⚠️ Falta o essencial: `ubind` é **rodízio** entre unidades do tipo; controle por lógica tem **timer de 10 s** sem ordens novas; `uradar`/`ulocate` têm cache temporal.

## Seção 5 — World processor
- ❌ Nomes/parâmetros: `getblock camada resultado x y`; `setblock camada bloco x y time rotação`; `spawn tipo x y rotação time resultado efeito`; `status efeito unidade duração`; `spawnwave x y natural`; `explosion time x y raio dano aéreo terrestre perfura efeito`; `cutscene ação p1 p2 p3 p4` (ações: `active`, `pan`, `zoom`, `stop`, `shake`, `getHud`, `setHud`).
- ⚠️ Faltam comandos privilegiados reais: `fetch`, `setrule`, `message`, `effect`, `weathersense`, `weatherset`, `setrate`, `sync`, `clientdata`, `getflag`, `setflag`, `setprop`, `playsound`, `playmusic`, `setmarker`, `makemarker`, `query`, `bullet`.

## Seção 6 — Boas práticas
- ⚠️ "Minimizar jumps / reutilizar variáveis": não são os gargalos. Reais: ipt (2/8/25 por tick), teto de 1.000 instruções, cache de radar, custo de `wait` mal usado. Processador dedicado por tarefa ✅ continua válido. Comentários com `#` ✅ funcionam no jogo.

## Seção 7 — Exemplos
- ❌ 7.1: `jump loop` sem condição não salta; `control` com ordem errada; `draw clear` com parâmetros deslocados. O `radar` do exemplo, ironicamente, está na ordem certa.
- ❌ 7.2: `set chegou unit control within ...` não é sintaxe; `itemDrop` com parâmetros errados; espera fixa de 5 s em vez de sensor de carga.
- ✅ A intenção dos dois exemplos é boa; reescritos na versão corrigida.

## Seção 8 — Referências
- ⚠️ Manter, mas a fonte decisiva para sintaxe é o registro de statements do código + teste no jogo, como o próprio repo já declara.

## Verificador `check_mlog.py` (leitura, sem executar)
- ❌ Falso positivo: rótulo marcado como erro — parser suporta.
- ⚠️ Comentário `#` tratado como problema — parser suporta; se for estilo do repo, documentar como estilo.
- ⚠️ Não detecta: ordem do `control`, `radar` sem fonte, sensor inexistente, nome de comando privilegiado errado, contagem de parâmetros da maioria dos comandos. A tabela completa dos 55 comandos com aridade está no guia corrigido e pode alimentar o verificador.

## Entrega
- `docs/guide.md`: versão auditada do guia (o histórico permanece como está, por rastreabilidade).
