# Harry Potter and the Philosopher's Stone (Harry Potter e a Pedra Filosofal) — Cheats PS4 GoldHEN e PCSX2

**Adaptação, testes e documentação:** **Rafael Campos - Rafiki**  
**Jogo:** *Harry Potter and the Philosopher's Stone* (PAL, `SLES-52055`)  
**Versão do projeto:** 1.0 — 29 de dezembro de 2026

Este repositório reúne os cheats testados para a edição PAL de **Harry Potter e a Pedra Filosofal** em dois ambientes:

- **PS4 + GoldHEN:** arquivo `.mc4` com opções independentes para **recarga manual de vida (600 pontos)** e **9.999 feijõezinhos**.
- **PCSX2 (computador):** arquivo `.pnach` com **vida de 600 pontos**, reaplicada pelo emulador, e **9.999 feijõezinhos**.

> **Limitação:** a versão PS4 **não dá invulnerabilidade contínua**: é preciso desativar e reativar a opção de vida para recarregar. No teste final, a barra principal perdeu aproximadamente **20%** da energia logo após a ativação e depois **estabilizou**. Esse comportamento é registrado, não foi corrigido.

## Compatibilidade testada

| Item | PS4 | PCSX2 |
|---|---|---|
| Jogo | PS2-FPKG do título `SLES52055` | Edição PAL `SLES-52055` |
| Identificação | App `01.00` | CRC `C71A6146` |
| Ambiente | PS4 firmware **14.05**, GoldHEN **2.4b19.2** | PCSX2 no Zorin Linux |
| Cheat de vida | **600 pontos**, recarga manual | **600 pontos**, reaplicação contínua |
| Feijõezinhos | **9.999** — validado | **9.999** — validado |
| Itens de missão | Não incluídos | Não incluídos |

O sucesso foi observado **nessas instalações**; outros FPKGs, regiões, CRCs e versões de emulador precisam de testes próprios.

## Arquivos do repositório

```text
HarryPotter-Philosophers-Stone-Cheats/
├── README.md
├── PS4-GoldHEN/
│   └── SLES52055_01.00.mc4
└── PCSX2/
    └── SLES-52055_C71A6146.pnach
```

**Nota para publicação:** o `.mc4` validado está no computador utilizado nos testes e **deve ser adicionado manualmente** à pasta `PS4-GoldHEN/`. Não confunda o arquivo final com as versões anteriores que tinham apenas a recarga de vida.

### Verificação de integridade

**PS4 — MC4 final (vida 600 + feijõezinhos):**

```text
Nome:   SLES52055_01.00.mc4
Bytes:  1473
SHA256: e02c8bc3b4db7f68b4888840d65b483b6affe9ac3d678d4b5d9a98a36ce9fed5
```

**PCSX2 — PNACH final (vida 600 + feijõezinhos):**

```text
Nome:   SLES-52055_C71A6146.pnach
SHA256: e751074b8c5f1b8dd16dd88d520f72574b7e6a9a15be9b5fc96815d097e2bb17
```

## Instalação — PS4 / GoldHEN

1. Feche completamente o jogo e habilite o FTP do GoldHEN.
2. Faça uma cópia de qualquer cheat anterior do mesmo título.
3. Transfira **`PS4-GoldHEN/SLES52055_01.00.mc4`** para:

   ```text
   /user/data/GoldHEN/cheats/mc4/SLES52055_01.00.mc4
   ```

4. Não mantenha arquivos JSON/SHN concorrentes ativos para o mesmo título e versão.
5. Abra o jogo e, no menu de cheats do GoldHEN, selecione independentemente:
   - **Recarga de Vida 600 - Rafiki:** preenche as seis barras; para recarregar novamente, desative e reative a opção.
   - **Feijoezinhos 9999 - Rafiki:** configura a quantidade de feijõezinhos ao ser acionada.

O carregamento automático ao iniciar o jogo **não foi confirmado**. A recarga funciona manualmente, mesmo após múltiplas reativações. Durante os testes, o PKG e os saves não foram modificados.

## Instalação — PCSX2

1. Confirme que o jogo executado é **PAL `SLES-52055`** e apresenta **CRC `C71A6146`**.
2. Abra **Configurações → Pastas → Cheats → Abrir** no PCSX2.
3. Copie o arquivo [`PCSX2/SLES-52055_C71A6146.pnach`](PCSX2/SLES-52055_C71A6146.pnach) para a pasta de cheats; não renomeie se sua versão do PCSX2 reconhece esse nome. Alternativamente, siga a convenção indicada pelo próprio PCSX2 para o mesmo CRC.
4. Habilite os cheats nas configurações do emulador/jogo e reinicie o jogo, se necessário.
5. Ative os grupos **vida 600** e **feijõezinhos 9999**.

No PCSX2, as seis barras de vida ficaram totalmente preenchidas no teste de 600 pontos. O arquivo aplica continuamente as duas escritas de vida. A aparência e a resposta a danos devem ser verificadas em cada versão do emulador.

## Outros emuladores PS2

O formato `.pnach` é originário do PCSX2. **Suporte ao formato não equivale a validação desses cheats nesse emulador.**

| Emulador / ambiente | Situação |
|---|---|
| **PCSX2** (Windows, Linux) | Formato nativo; cheats testados no Zorin Linux |
| **RetroArch — LRPS2** | Suporte documentado a arquivos PNACH, normalmente por CRC |
| **NetherSX2 / AetherSX2** (Android) | Utilizam patches/cheats PNACH; esta versão do jogo não foi testada |
| **Play!** | Suporte direto a este PNACH não confirmado |
| **GoldHEN / PS4** | Usar o **MC4** acima, não o PNACH diretamente |

A nomenclatura e a localização dos arquivos podem mudar conforme o aplicativo. O CRC precisa corresponder ao executável da edição utilizada.

### Referências de compatibilidade

- [PCSX2 — Writing Patches](https://pcsx2.net/docs/advanced/writing-patches/)
- [Libretro — LRPS2](https://docs.libretro.com/library/lrps2/)
- [Libretro — cheats PNACH no LRPS2](https://www.libretro.com/index.php/lrps2-the-new-playstation2-core-with-a-brand-new-lle-renderer/)
- [NetherSX2 — projeto de manutenção](https://github.com/Trixarian/NetherSX2-patch)
- [GoldHEN — projeto oficial](https://github.com/GoldHEN/GoldHEN)
- [Bucanero — conversor MC4](https://github.com/bucanero/save-decrypters/tree/master/mc4-cheat-decrypter)

## Referência técnica dos cheats

Endereços RAM do **Emotion Engine** no jogo PAL, não offsets genéricos de jogos PS4:

| Finalidade | Endereço PS2 | Valor hexadecimal | Interpretação |
|---|---|---|---|
| Vida atual | `003949A0` | `44160000` | `600.0`, float32 |
| Vida máxima | `003949A4` | `44160000` | `600.0`, float32 |
| Feijõezinhos (campo 1) | `00394998` | `270F` | 9999, 16 bits |
| Feijõezinhos (campo 2) | `0039499A` | `270F` | 9999, 16 bits |

**Autoria e créditos:** adaptação dos cheats para PCSX2/GoldHEN, testes e documentação por **Rafael Campos - Rafiki**. Os códigos RAW de referência são atribuídos ao **PSX Data Center**; não são reivindicados como descoberta original.

## Avisos

- Use com cópias de segurança dos saves; não inclua itens de missão sem testar o efeito na progressão.
- Os scripts Lua experimentais e as versões JSON/SHN sem efeito não fazem parte deste lançamento.
- Não distribua BIOS, ISOs ou FPKGs comerciais com este repositório; publique apenas os arquivos de cheats e a documentação.
- Projeto de fãs, sem vínculo com os titulares da franquia ou com os desenvolvedores dos emuladores.
