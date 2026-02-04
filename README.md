# bootcamp-machine-learning
Atividade 1 - Bootcamp de Machine Learning - Insituto Atlântico Avanti

# 1. Explique, com suas palavras, o que é machine learning?  
ML seria basicamente ensinar o computador a aprender sozinho a partir de 
exemplos apresentados a ele. A partir desses exemplos a máquina consegue 
identificar padrões e tomar decisões por conta própria. Esse tipo de aprendizado 
está diretamente relacionado a como nós replicamos o aprendizado dentro da 
sociedade. A exemplo da aula de nivelamento onde usamos partes do carro, 
podemos ensinar as crianças a identificar um automóvel de corrida a partir da 
visualização de imagens de algumas partes como: pneus com aros grandes, 
retrovisores estilizados, portas e itens muito característicos como o aerofólio. 
Assim, a partir da visualização dessas imagens, a criança conseguiria distinguir 
um carro comum de um carro de corrida.  


# 2. Explique o conceito de conjunto de treinamento, conjunto de validação e 
conjunto de teste em machine learning. 
O conjunto de treinamento seria o material de estudo, ou seja, os dados que são 
usados para ensinar o modelo.  
O conjunto de validação é usado na verificação de aprendizado. É como fazer 
questões antes da prova, assim sabemos se o modelo está conseguindo evoluir 
no aprendizado.  
O conjunto de testes é o avaliador final de desempenho do modelo. Nele são 
apresentados novos dados não vistos pelo modelo, que servem de parâmetro para 
avaliar o aprendizado.  


# 3. Explique como você lidaria com dados ausentes em um conjunto de dados de 
treinamento.  
Podemos apagar, se não forem muito importantes. Podemos também preencher 
com uma média ou mediana. É possível também estimar o valor faltante a partir 
de um modelo. Como visto na aula de nivelamento, no Pandas temos o isna() para 
verificar valores ausentes, o fillna() para preencher valores ausentes e o dropna() 
para remover valores ausentes.  


# 4. O que é uma matriz de confusão e como ela é usada para avaliar o desempenho 
de um modelo preditivo?  
É uma tabela muito útil para mostrar os erros e acertos do modelo de 
classificação. Conseguimos verificar quantas previsões obtiveram êxito e quantas 
não obtiveram. A matriz comprara o que o modelo previu com o que era 
verdadeiro.  


# 5. Em quais áreas (tais como construção civil, agricultura, saúde, manufatura, 
entre outras) você acha mais interessante aplicar algoritmos de machine learning? 
Acho mais interessante o ML aplicado na saúde e na agricultura. Na saúde é de 
suma importância na detecção de doenças, auxiliando de maneira direta e eficaz 
os médicos nas análises de exames. Já na agricultura, podemos usar dados do 
solo, como imagens, para tomar decisões que implicam diretamente na forma 
como o agricultor executa o planejamento da colheita, no intuito de usar a 
tecnologia a favor de uma produtividade maior. Um exemplo é o uso de imagens 
que identificam áreas de colheita mais afetadas por pragas. O machine learning 
pode atuar auxiliando na aplicação de pesticidas onde é mais necessário. 
