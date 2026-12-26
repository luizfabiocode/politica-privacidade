# Política de Privacidade do Controle Condomínio

Última atualização: 26 de dezembro de 2026

O Controle Condomínio é um aplicativo para Windows de administração de condomínios. Ele guarda todas as informações no próprio computador em que está instalado. **Nós, os desenvolvedores, não recebemos, não acessamos e não armazenamos os dados cadastrados.**

## 1. Quem é responsável pelos dados

O condomínio, ou quem o administra (síndico ou administradora), decide quais dados cadastrar e para quê. Para a Lei Geral de Proteção de Dados (LGPD, Lei nº 13.709/2018), ele é o **controlador**. O desenvolvedor fornece o programa e não trata esses dados, porque eles não saem do computador do usuário por ação do aplicativo.

## 2. Quais dados podem ser cadastrados

- **Pessoas** (proprietários, inquilinos, hóspedes e representantes): nome, CPF ou CNPJ, data de nascimento, e-mail e telefone.
- **Unidades e ocupações:** propriedade, locação, temporada, datas, vagas e histórico.
- **Veículos:** placa, tipo, marca, modelo e cor.
- **Multas e cobranças:** descrição, valores, vencimentos e situação.
- **Documentos anexados** pelo usuário, como procurações e contratos.
- **Usuários do aplicativo:** nome, login e perfil de acesso. A senha é guardada só como um código derivado (argon2id), que não permite lê-la.
- **Registro de auditoria:** qual usuário fez cada operação e quando. CPF, nomes e contatos das pessoas cadastradas são omitidos.

Esses dados servem para administrar o condomínio. Cabe ao controlador definir a base legal, cadastrar só o necessário e informar os titulares.

## 3. Onde os dados ficam

Os dados ficam em `%LOCALAPPDATA%\ControleCondominio`, na conta do Windows que usa o aplicativo. Na versão instalada pela Microsoft Store, o Windows mantém essa pasta dentro da área privada do aplicativo.

Não há nuvem, sincronização nem cópia em servidores nossos.

## 4. Internet e telemetria

O aplicativo funciona sem internet. Ele não envia dados de uso, relatórios de erro, publicidade ou qualquer informação cadastrada.

Alguns botões abrem outro programa, sempre por ação do usuário:

- **WhatsApp:** abre no navegador um endereço `wa.me` com o número de telefone da pessoa. A partir daí vale a política do WhatsApp.
- **Atualizações:** abre a Microsoft Store.
- **Política de Privacidade:** abre esta página no navegador.

O Windows, a Microsoft Store e o componente WebView2, usado para exibir as telas, são da Microsoft e seguem a política de privacidade dela. A Microsoft pode coletar dados de instalação e de diagnóstico conforme as configurações do Windows.

## 5. Como os dados são protegidos

- **Documentos anexados** são gravados cifrados com AES-256-GCM. A chave é protegida pelo PIN do aplicativo.
- **Acesso** por PIN e por usuário e senha, com perfis de permissão, limite de tentativas e bloqueio por inatividade. Operações sensíveis pedem a senha de novo.
- **Backups** (`.ccbackup`) são cifrados com uma senha escolhida pelo usuário.

Dois pontos exigem cuidado do usuário:

- **O banco de dados local**, com os cadastros, não é cifrado pelo aplicativo. Ele depende da proteção da conta do Windows. Use senha no Windows e, se possível, a criptografia de disco (BitLocker ou Criptografia do dispositivo).
- **As planilhas CSV exportadas** não são cifradas. Guarde-as em local seguro e apague-as quando não precisar mais.

O aplicativo mantém um registro local de erros, limitado a cerca de 4 MB. Ele oculta automaticamente CPF, CNPJ, telefone, e-mail e placa, e não é enviado a ninguém.

## 6. Por quanto tempo os dados são guardados

- **Cadastros e histórico** ficam até o aplicativo ser desinstalado. Registros encerrados são marcados como inativos, e não apagados, para preservar o histórico do condomínio.
- **Backups criados pelo usuário** ficam onde ele os salvou, sem prazo. O aplicativo não os apaga.
- **Cópias internas de segurança** ficam na pasta de dados. O aplicativo cria uma antes de atualizar o formato do banco (pasta `backups`) e outra ao restaurar um backup (pastas `anterior-...`). Elas contêm o banco sem criptografia. Sempre que é aberto, o aplicativo apaga as cópias com **mais de 7 dias**, exceto:
  - as **3 cópias mais recentes**, somando os dois tipos;
  - a **última cópia de cada tipo**, que permite desfazer a atualização ou a restauração mais recente.

  Essas exceções não têm prazo: ficam até serem substituídas por cópias mais novas, apagadas manualmente ou removidas na desinstalação.

**Atenção:** backups e cópias internas antigas ainda contêm os dados de pessoas anonimizadas depois que eles foram feitos. Restaurar um backup antigo traz esses dados de volta. Ao atender a um pedido de exclusão, o controlador deve também eliminar as cópias antigas de que não precisa e refazer a anonimização se restaurar uma delas.

## 7. Desinstalar apaga os dados

**Ao desinstalar o aplicativo, o Windows apaga todos os dados e documentos guardados neste computador.** Não temos cópia e não é possível recuperá-los. Antes de desinstalar, faça um backup pelo aplicativo em outro disco ou pendrive.

Backups e planilhas salvos em outras pastas não são apagados na desinstalação.

## 8. Direitos dos titulares

A LGPD (art. 18) garante ao titular, entre outros, o direito de confirmar o tratamento, acessar e corrigir seus dados, pedir a anonimização ou a eliminação do que for desnecessário, obter informações sobre compartilhamento e revogar o consentimento.

**O pedido deve ser feito ao condomínio ou à administradora**, que são quem possui os dados. Nós não temos como consultar, corrigir ou apagar o que está em computadores de terceiros.

O aplicativo ajuda o controlador a atender aos pedidos:

- **Acesso e correção:** pela ficha da pessoa.
- **Anonimização:** remove nome, CPF ou CNPJ e contatos, e destrói os documentos anexados à pessoa. Só é possível quando ela não tem mais vínculos ativos no condomínio. Registros históricos, como datas e valores, permanecem sem identificá-la no cadastro.

A anonimização não altera textos livres (observações e descrições), documentos anexados a outros registros, como contratos e procurações, planilhas exportadas nem backups. O controlador deve revisá-los.

O titular também pode reclamar à Autoridade Nacional de Proteção de Dados (ANPD), em <https://www.gov.br/anpd>.

## 9. Contato

Dúvidas sobre esta política ou sobre o funcionamento do aplicativo:

- **Responsável pelo aplicativo (editor):** Luiz Fabio
- **E-mail de contato / Encarregado LGPD:** luizfabiocamargo@gmail.com

Não envie dados pessoais de moradores nem arquivos de backup por esse canal.

## 10. Mudanças nesta política

Se o aplicativo passar a tratar dados de outra forma, esta página será atualizada, com nova data no início, antes da versão que trouxer a mudança.
