# K-Pop Ontology

Este projeto apresenta uma ontologia formalizada do domínio K-Pop, focando na estruturação do conhecimento sobre Boy Groups, Girl Groups, Artistas Solo, seus membros, agências de entretenimento e outros conceitos relacionados. Desenvolvida usando OWL (Web Ontology Language) no Protégé, esta ontologia visa fornecer uma base de conhecimento rica e interconectada para pesquisa, análise de dados e aplicações semânticas no vasto e dinâmico mundo do K-Pop.

## Por Que uma Ontologia K-Pop?

O universo do K-Pop é caracterizado por uma explosão de informações: centenas de grupos e artistas, milhares de músicas e álbuns, complexas relações entre membros, sub-units e agências, além de uma rica terminologia própria. A falta de uma estrutura de dados padronizada e semanticamente rica dificulta a recuperação eficiente de informações, a identificação de padrões e a construção de sistemas inteligentes.

Esta ontologia propõe solucionar esse desafio ao:
*   **Organizar** o conhecimento de forma hierárquica e relacional.
*   **Permitir Consultas Complexas** que vão além da busca textual.
*   **Facilitar a Reutilização** de dados e conceitos por outras aplicações.
*   **Estabelecer Definições** claras para termos do domínio K-Pop.

## Questões de Competência (Competency Questions - CQs)

*   Quais são os membros de um grupo específico (e suas posições)?
*   Qual agência de entretenimento gerencia um artista ou grupo?
*   Qual é a data de debut de um grupo ou artista solo?
*   Qual o nome do fandom de um grupo?

## Estrutura da Ontologia

A ontologia é composta por Classes, Data Properties (atributos) e Object Properties (relações), todas definidas em OWL.

### **Classes Principais:**
A hierarquia de classes organiza os conceitos do domínio K-Pop, desde entidades gerais até especializações específicas.

*   `KpopEntity` (Entidade K-Pop)
    *   `KpopArtist` (Artista K-Pop)
        *   `KpopGroup` (Grupo K-Pop)
            *   `BoyGroup`
            *   `GirlGroup`
        *   `SoloArtist` (Artista Solo)
        *   `GroupMember` (Membro de Grupo)
    *   `EntertainmentAgency` (Agência de Entretenimento)
    *   `Fandom`
    *   `GroupPosition` (Posição no Grupo: Leader, MainVocalist, Rapper, etc.)

### **Propriedades (Data & Object Properties):**
As propriedades estabelecem os atributos e as relações entre as entidades, permitindo a interconexão do conhecimento.

**Data Properties:**
*   `hasFullName` (Nome Completo)
*   `hasStageName` (Nome Artístico)
*   `hasDebutDate` (Data de Debut)
*   `hasFandomName` (Nome do Fandom)
*   `hasBirthDate` (Aniversário do Artista)
*   `hasGroupName` (Nome do Grupo)
*   `hasNationality` (Nacionalidade do Artista)
*   `hasNumberOfMembers` (Números de Integrantes no Grupo)

**Object Properties (Relações):**
*   `isMemberOf` / `hasMember` (Membro de um Grupo / Grupo que tem Membro)
*   `managedBy` / `manages` (Gerenciado por Agência / Agência que gerencia)
*   `holdsPosition` (Membro que detém uma Posição no Grupo)

## 🚀 Como Utilizar / Consultar a Ontologia

A ontologia está disponível no formato OWL (.owl), que pode ser aberto e explorado em qualquer editor de ontologias compatível com OWL (e.g., Protégé).

Para realizar consultas, pode-se utilizar a linguagem **SPARQL**. 
**Listar todos os Boy Groups:**
```sparql

SELECT ?boyGroup ?groupName
WHERE {
  ?boyGroup a kpop:BoyGroup .
  ?boyGroup kpop:hasGroupName ?groupName .
}
```

## Licença
Esta ontologia é disponibilizada sob a licença Creative Commons Attribution 4.0 International (CC BY 4.0). Você é livre para compartilhar e adaptar, desde que dê o crédito apropriado ao criador original e indique se foram feitas alterações.

## Contato
Bruna Ziesemer
[brunaziesemer.ufsc@gmail.com]
