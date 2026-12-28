> **AVISO DE MIGRAÇÃO (v0.9.5):** Este projeto foi unificado em um único repositório público:
> **[https://github.com/tennuca-star/the-resistance-switch](https://github.com/tennuca-star/the-resistance-switch)** (código-fonte, docs, previews e Releases no mesmo lugar).
>
> Este repositório (`the-resistance-switch-downloads`) permanece apenas como ponte temporária até a `v0.9.5` para permitir que consoles já instalados migrem pelo Wi-Fi sem retirar o microSD.

# The Resistance — Downloads para Nintendo Switch

Arquivo do jogo **The Resistance** (homebrew `.nro`) para Nintendo Switch
desbloqueado. Este repositório contém só o arquivo pronto para instalar e o
`manifest.json` que o botão de atualização dentro do jogo consulta.

## Instalar (primeira vez)

1. Baixe `the-resistance-switch.nro` na aba **Releases** (versão mais recente).
2. Copie para o cartão microSD em `sdmc:/switch/the-resistance-switch.nro`.
3. Abra pelo Homebrew Menu (segurando `R` ao abrir um jogo) ou pelo seu atalho.

## Atualizar depois

Dentro do jogo: **ATUALIZAÇÕES → Verificar Atualização no GitHub → Baixar e
Instalar**. Sem computador ligado: se houver versão nova, ele baixa e troca o
arquivo com cópia de segurança; se não houver, ele avisa e não mexe em nada.

## Se o jogo travar ou fechar

O jogo grava um log automático (novo a cada abertura) e mostra
um contador de segundos/memória/último botão na tela inicial e nas
configurações. Na v1.1.2 o log ficou bem mais completo (boot passo a passo,
memória a cada 250ms no começo, tempo de frame, GC e contadores de desenho).
Na v1.1.3 ele mostra também quanto cada coleta de lixo liberou (gcLiberou).
Na v1.1.4 ele registra o custo de memória de cada desenho e de cada
camada da tela (linhas `desenho#N`), além do cache de telas.
Na v1.1.5 o jogo abre com uma tela de loading que prepara as telas
frequentes e guarda o cache versionado em
`sdmc:/switch/the-resistance/cache/v<versão>/` (pasta nova a cada
atualização ou troca de tema, sem reaproveitar cache velho).
Na v1.1.6 a resolução cheia nítida voltou (1280×720; a meia resolução da
v1.1.5 ficou borrada), o loading não pré-desenha telas (são guardadas sob
demanda) e o desenho passou para a GPU com cache gráfico limitado, para
atacar o acúmulo de memória.
Na v1.1.7 o cache de telas acerta na revisita (a chave não muda mais com
emergência/controles), tudo do jogo fica na pasta única
`sdmc:/switch/the-resistance/` (log único `diagnostico.log` com o sistema
coletado, `save.json`, `backup.nro` e `cache/v<versão>/`; só o `.nro` fica
solto em `sdmc:/switch/`) e o atualizador tenta 3 vezes com erro detalhado.
Envie a pasta `the-resistance/` para ajudar a descobrir a causa.
Na v1.1.8 o foco deixou de ser uma tela nova: cada tela/aba tem uma
base guardada e o foco é só uma moldura desenhada por cima, então navegar
pelo menu, regras, configurações e atualizações não acumula memória a
cada clique (misses de um dígito no log).
