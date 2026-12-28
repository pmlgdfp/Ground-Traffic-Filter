# Ground Traffic Filter

Os aviões no chão não aparecem no radar.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest) · [Manual em PDF](manual/Ground-Traffic-Filter-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Ground-Traffic-Filter/total?label=downloads)

![Ground Traffic Filter](images/ground-filter.png)

## Instalar e usar, em resumo

1. Descarrega [`Ground-Traffic-Filter-Quick.exe`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Na primeira vez, espera que diga **Ground Traffic Filter ready**, fecha e volta a abrir. Os aviões no chão deixam de aparecer no radar.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Ground Traffic Filter** tira do radar os aviões que estão no chão, assumidos ou não. No radar de solo continuam a ver-se.

### Para que serve

- Ter o radar limpo por cima do aeroporto.
- Quando o avião que tens aterra, desaparece sozinho do radar.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Ground-Traffic-Filter-Quick.exe`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Ground-Traffic-Filter-Setup.exe`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Ground-Traffic-Filter.zip`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Ground-Traffic-Filter.dll`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Ground-Traffic-Filter-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Ground Traffic Filter** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Ground-Traffic-Filter-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Ground-Traffic-Filter-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Ground-Traffic-Filter.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Linhas das definições

Só à mão. O rápido e o instalador já as juntam.

Assim o TopSky e o EuroScope deixam de desenhar aviões só com o plano de voo, que apareciam no aeroporto antes de descolar.

| Ficheiro | Onde | O que escrever |
|---|---|---|
| `TopSkySettingsLocal.txt` (pasta do TopSky) | No princípio | `System_FPASD=0` |
| `General_TopSky.txt` (pasta Settings) | Muda a linha que lá está | `m_ShowSimulatedData:0` |

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Ground-Traffic-Filter.dll**.
3. Clica em **Ground Traffic Filter** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Ground-Traffic-Filter-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Ground-Traffic-Filter-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Ground Traffic Filter**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## No radar

### Antes e depois

![Antes e depois](images/ground-filter-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Aviões na placa e a rolar, com as etiquetas umas por cima das outras. |
| **2** | Só fica o que está no ar. |

## Passo a passo

### Usar

1. Abre o EuroScope. Na primeira vez o plugin prepara o ficheiro do sector e diz **Ground Traffic Filter ready**.
2. Fecha e abre o EuroScope. A partir daí não é preciso mais nada.

### O que acontece com um avião teu

1. **A aterrar:** quando passa abaixo dos 700 pés sobre o aeroporto, sai do radar.
2. **No chão:** abaixo de 40 nós, passa sozinho para o GND. Sem GND ligado, deixa de ser teu.
3. **A descolar:** aparece no radar aos 700 pés.

### Ficar com os aviões depois de aterrarem

1. Escreve `.LFRTERM` e carrega em <kbd>Enter</kbd>. Outra vez volta ao normal.

> [!NOTE]
> O ficheiro `.ese` que lá estava fica guardado ao lado, com `.before` no fim do nome. O rápido tira tudo outra vez.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRTERM` | Liga ou desliga a passagem automática ao aterrar. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Os aviões no chão continuam a aparecer. | Fecha e abre o EuroScope. Se a vACC mandou um sector novo, o plugin prepara-o ao abrir: fecha e abre mais uma vez. |
| Diz que o sector não tem **[RADAR]**. | Esse ficheiro `.ese` não diz onde há radar, e aí o EuroScope mostra tudo. Não dá com esse sector. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Ground-Traffic-Filter/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Ground-Traffic-Filter
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
