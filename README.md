Simulação de Ataques de Força Bruta e Password Spraying com Medusa
⚠️ Aviso: Todos os testes deste repositório foram realizados exclusivamente para fins educacionais, em ambiente controlado e isolado.
📌 Objetivo

Neste desafio, aprendi sobre ataques de força bruta (Brute Force) e Password Spraying utilizando a ferramenta Medusa através do Linux, em conjunto com o Metasploitable 2, um ambiente controlado utilizado para simular ataques e validar conceitos de segurança.

Também pratiquei a simulação de ataques em aplicações Web utilizando o DVWA (Damn Vulnerable Web Application), com o objetivo de compreender na prática como essas técnicas funcionam.

🛠️ Ambiente e Ferramentas
Sistema operacional: Linux
Ferramenta de ataque: Medusa
Alvos de laboratório: Metasploitable 2 e DVWA (Damn Vulnerable Web Application)
Arquivos de apoio: Wordlists contendo combinações de senhas em arquivos .txt.
🧪 Cenários Testados
1. Ataque de Força Bruta (Brute Force)

Neste teste, aprendi como funciona um ataque de força bruta utilizando a ferramenta Medusa. Nesse cenário, a ferramenta tenta realizar várias autenticações utilizando o mesmo usuário e diferentes combinações de senhas, descritas em arquivos .txt (wordlists).

O objetivo foi compreender como esse tipo de ataque funciona e como uma grande quantidade de combinações pode ser utilizada para testar a segurança de autenticação de um sistema.

2. Ataque Password Spraying

Também pratiquei o conceito de Password Spraying, que funciona de maneira diferente da força bruta tradicional.

Nesse método, é utilizada uma única senha, geralmente comum ou padrão, para testar diferentes usuários. Essa abordagem busca evitar bloqueios automáticos dos sistemas, que podem ocorrer quando muitas tentativas de senha são realizadas consecutivamente contra uma mesma conta.

3. Simulação em Aplicação Web (DVWA)

Utilizamos o DVWA (Damn Vulnerable Web Application) para simular um ataque em uma aplicação Web.

Através desse ambiente vulnerável e controlado, foi possível observar na prática como testes de autenticação podem ser realizados em aplicações Web e compreender a importância de implementar mecanismos de proteção contra tentativas indevidas de acesso.

📸 Evidências

![brutal_force](./imagens/brutal_force.png)

![enum4](./imagens/enum4.png)

![enum4_2](./imagens/enum4_2.png)

![medusa1](./imagens/medusa1.png)

![pass](./imagens/pass.png)

![spray](./imagens/spray.png)

![spray_1](./imagens/spray_1.png)

![users](./imagens/users.png)

!Evidência dos testes realizados

🛡️ Aprendizados e Contramedidas

Durante esse desafio, pude compreender melhor como funcionam os ataques de força bruta e Password Spraying, além de conhecer ferramentas utilizadas em testes de segurança, como a Medusa.

Algumas medidas importantes para proteger sistemas reais contra esses ataques são:

Senhas fortes: utilizar senhas complexas, únicas e difíceis de adivinhar.
Bloqueio e limitação de tentativas: implementar mecanismos de proteção contra excesso de tentativas de autenticação.
Autenticação em duas etapas (2FA): adicionar uma camada extra de segurança ao processo de login.

Conclusão: Esse laboratório foi importante para desenvolver meus conhecimentos em segurança da informação, entender o funcionamento de ataques contra mecanismos de autenticação e conhecer algumas das principais formas de prevenção.
