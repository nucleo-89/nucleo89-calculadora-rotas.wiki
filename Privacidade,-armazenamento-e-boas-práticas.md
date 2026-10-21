## 16. Privacidade, armazenamento e boas práticas

O código analisado calcula os indicadores no navegador e usa o
armazenamento local do navegador para o histórico. Isso significa que os
dados dependem do dispositivo e do perfil em que foram registrados; não
há sincronização automática na nuvem pela lógica descrita.

Boas práticas: faça backup JSON regular; mantenha uma cópia fora do
telefone/computador; não registre informações pessoais de clientes que
não sejam necessárias; confira os valores antes de salvar; use o mesmo
critério de contagem entre rotas; atualize as provisões por km quando
sua realidade mudar.

O modo PWA/offline depende do navegador, da instalação e do cache. Uma
atualização do aplicativo pode levar algum tempo para aparecer em uma
instalação já aberta; se algo parecer desatualizado, feche e reabra o
app e verifique a versão publicada.