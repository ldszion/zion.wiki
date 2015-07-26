#Requisitos do projeto Zion.

### Regras de permissões
**Coisas que um usuário comum pode fazer**
- Registrar-se no sistema com nome, email, senha e ala
- Completar suas informações de conta preenchendo telefone, avatar e contato de emergência. Outros campos opcionais são:
  + Endereço
  + Data de aniversário
- Inscrever-se em um evento de sua região
- Cancelar inscrição de um evento

**Coisas que um membro do bispado pode fazer**
- Ver os jovens de sua ala que se inscreveram em algum evento
- Alterar a ala de um jovem caso este não seja de sua ala
- Confirmar o pagamento de um jovem a um evento quando este for um evento pago

**Coisas que um líder regional pode fazer**
- Criar, editar ou remover um evento regional
- Ver todos os eventos de sua região
- Ver todos os participantes de um evento
- Confirmar o pagamento de um jovem a um evento quando este for um evento pago
- Alterar perfil de um usuário até no máximo um nível abaixo do seu

**Coisas que um administrador pode fazer**
- Criar unidades: regiões, estacas e alas
- Alterar perfil de usuários
- Confirmar pagamento de jovens

### Regras de Negócio
**Remoção de Unidades**

Quando uma unidade é removida todos os dados relacionados a unidade em si são removidas, isto inclui:
- usuários
- inscrições
- eventos
- e outras unidades, em caso de região e estaca.

### Requisitos para os Eventos
- Os eventos podem ser classificados como **público** ou **privado** como o facebook.
- Podem participar de um evento aqueles que foram convidados a participar.
- Todo o evento tem o criador que é quem gerencia os eventos.
- O criador pode convidar regiões, estacas, alas inteiras e usuários para participar do evento.