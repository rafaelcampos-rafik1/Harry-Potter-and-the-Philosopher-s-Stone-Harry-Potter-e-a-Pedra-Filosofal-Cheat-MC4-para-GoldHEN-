# Harry Potter and the Philosopher's Stone (Harry Potter e a Pedra Filosofal) — Cheat MC4 para GoldHEN no PS4

![Plataforma](https://img.shields.io/badge/plataforma-PS4%20%2F%20PS2--FPKG-blue)
![Formato](https://img.shields.io/badge/formato-MC4-orange)
![Status](https://img.shields.io/badge/status-testado%20no%20PS4-success)

Arquivo de cheat **MC4 para GoldHEN** que aumenta a capacidade de vida de Harry para **seis barras** e permite **restaurá-las manualmente**, desativando e reativando o cheat no menu durante o jogo.

> [!IMPORTANT]
> **Não é vida infinita automática.** Harry continua recebendo dano. Cada nova ativação do cheat restaura as barras de vida. O teste com reaplicação automática no GoldHEN não foi concluído com sucesso.

## Compatibilidade verificada

| Item | Ambiente testado |
|---|---|
| Jogo | Harry Potter and the Philosopher's Stone / Harry Potter e a Pedra Filosofal |
| Plataforma | PlayStation 4 executando conversão PS2-FPKG |
| Title ID do FPKG | `SLES52055` |
| Versão do aplicativo | `01.00` |
| Versão do jogo PS2 de origem | PAL, `SLES-52055` |
| GoldHEN utilizado | `2.4b19.2` |
| Firmware do PS4 testado | `14.05` |
| Formato | `.mc4` |
| Processo indicado no cheat | `eboot.bin` |
| Data dos testes | 28/12/2026 |

**Atenção:** a compatibilidade foi comprovada **nesse FPKG e nesse ambiente**. Outros PKGs, regiões, versões ou bases de emulador PS2 podem comportar-se de outra forma. O identificador `SLES52055` aqui é o Title ID usado pelo pacote convertido; não se deve presumir compatibilidade com outros Title IDs.

## Arquivo

**Nome obrigatório neste FPKG:** `SLES52055_01.00.mc4`

Quando o arquivo for incluído neste repositório, baixe-o aqui: [`SLES52055_01.00.mc4`](./SLES52055_01.00.mc4).

| Propriedade | Valor |
|---|---|
| Tamanho | `998 bytes` |
| SHA-256 | `22877985fb39844188b892d8b644c52863582201d14927f4b9f2abfc23f28602` |

Verificação opcional de integridade no Linux:

```bash
sha256sum SLES52055_01.00.mc4
```

O resultado deve corresponder ao hash acima. **Este README não substitui o arquivo MC4**: ambos precisam ser publicados se a intenção é disponibilizar o cheat para download.

## Instalação

1. Inicie o GoldHEN no PS4 e habilite seu servidor FTP.
2. Com o jogo **fechado**, conecte-se ao PS4 por um cliente FTP.
3. Transfira `SLES52055_01.00.mc4` para:

   ```text
   /user/data/GoldHEN/cheats/mc4/SLES52055_01.00.mc4
   ```

4. Para o mesmo Title ID e versão, **não mantenha cheats JSON ou SHN concorrentes ativos**.
5. Inicie o jogo, abra o menu de cheats do GoldHEN (por padrão, pressionando e segurando **SHARE**, dependendo da configuração) e ative **Vida Infinita 512 - Experimental**.

> [!NOTE]
> O nome mostrado no menu é o nome cadastrado no arquivo de teste. O comportamento efetivamente validado é de **recarga manual de vida**, apesar do nome experimental.

Referência: [documentação do menu de cheats do GoldHEN](https://github.com/GoldHEN/GoldHEN/blob/master/CHEATMENU.md).

## Como usar durante o jogo

1. Ative o cheat para aumentar a vida para **seis barras cheias**.
2. Continue jogando normalmente. **Harry ainda perde energia quando sofre ataques**.
3. Quando precisar recuperar a energia, abra o menu GoldHEN, **desative** e **ative novamente** o cheat.
4. As barras serão restauradas.

**Observação:** no ambiente testado, o cheat **não foi aplicado automaticamente após reiniciar o jogo**. Foi necessário ativá-lo novamente pelo menu.

## Testes realizados

| Teste | Resultado |
|---|---|
| MC4 exibido no menu GoldHEN | ✅ Aprovado |
| Ativação manual | ✅ Aprovado |
| Aumento da vida em mais cinco barras (total: seis) | ✅ Aprovado |
| Recarga ao desativar e reativar | ✅ Aprovado |
| Repetição da recarga durante o jogo | ✅ Aprovado |
| Imunidade a dano / vida infinita contínua | ❌ Não disponível |
| Aplicação automática ao abrir o jogo | ❌ Não observada |
| Testes com outras versões e outros FPKGs | Não realizados |

### Referência técnica

Os endereços PS2 abaixo foram confirmados na versão PAL `SLES-52055` em execução no PCSX2:

| Campo | Endereço EE | Valor de teste |
|---|---|---|
| Vida atual | `0x003949A0` | `0x44000000` |
| Vida máxima | `0x003949A4` | `0x44000000` |

`0x44000000` representa **512,0 em float32**.

O cheat PNACH de referência utilizou reaplicação contínua no PCSX2:

```ini
patch=1,EE,003949A0,word,44000000
patch=1,EE,003949A4,word,44000000
```

No PS4, a aplicação MC4 foi montada com os endereços de memória utilizados no processo do emulador (`0x80003949A0` e `0x80003949A4`). **Não são endereços intercambiáveis em qualquer jogo ou processo**, e o GoldHEN demonstrou comportamento diferente do PCSX2: uma nova ativação recarrega a vida, mas não ocorre restauração contínua.

A conversão e a validação de integridade do MC4 foram realizadas com o projeto [save-decrypters — mc4-cheat-decrypter, de Bucanero](https://github.com/bucanero/save-decrypters/tree/master/mc4-cheat-decrypter), testando criptografia, descriptografia e recuperação do mesmo XML após preenchimento até múltiplo de 16 bytes.

## Solução de problemas

- **Cheat não aparece:** confira o Title ID `SLES52055`, a versão `01.00`, o nome do arquivo, a pasta `mc4` e se o menu de cheats do GoldHEN está habilitado.
- **Cheat aparece, mas não funciona:** pode ser outro FPKG/base de emulador ou conflito com outro arquivo do mesmo jogo e versão.
- **As barras diminuem com ataques:** esse é o comportamento esperado; desative e reative para restaurá-las.
- **Após iniciar o jogo as barras estão normais:** abra o menu e ative o cheat manualmente.
- **Comportamento inesperado:** desative o cheat e remova o arquivo. Evite salvar durante testes de compatibilidade em novos FPKGs.

## Limitações e responsabilidade

- Projeto comunitário e **não oficial**, sem vínculo com Sony, GoldHEN ou os detentores dos direitos de Harry Potter.
- O arquivo é destinado ao **uso local e experimental** em ambiente compatível.
- Nenhum PKG, ISO, BIOS ou conteúdo comercial do jogo é distribuído neste repositório.
- Não é necessário utilizar depuradores em memória para instalar ou usar este MC4.
- Preserve seus arquivos de salvamento e utilize por sua conta e risco.

## Créditos e referências

- [GoldHEN — documentação oficial do Cheat Menu](https://github.com/GoldHEN/GoldHEN/blob/master/CHEATMENU.md).
- [GoldHEN Cheat Repository](https://github.com/GoldHEN/GoldHEN_Cheat_Repository).
- [Bucanero — MC4 Cheat Decrypter](https://github.com/bucanero/save-decrypters/tree/master/mc4-cheat-decrypter).

**Status do projeto:** versão MC4 com **recarga manual de vida aprovada no PS4**. Não há necessidade de instalar patches Lua ou reconstruir o FPKG para usar esta versão.
