Durante o desenvolvimento do Aurora Web, ocorreu o primeiro conflito de merge do projeto ao tentar integrar alterações da branch react à branch main.

A branch react continha a versão mais recente e correta do projeto. Entretanto, alguns dos mesmos arquivos também possuíam alterações na main, fazendo com que o Git não conseguisse determinar automaticamente qual conteúdo deveria permanecer após o merge.

O conflito

O conflito ocorreu durante o processo:

git switch main
git pull origin main
git merge react

Ao identificar alterações incompatíveis entre as duas branches, o Git interrompeu o merge para que os conflitos fossem resolvidos manualmente antes da integração.

Neste caso, a decisão tomada foi manter como definitiva a versão presente na branch react, descartando, nos arquivos conflitantes, a versão correspondente à main.

Resolução

Como o merge foi iniciado a partir da main, durante o conflito:

ours representava a versão da main;
theirs representava a versão da react.

Como a intenção era preservar a versão da react, os arquivos conflitantes foram resolvidos utilizando:

git checkout --theirs .

Em seguida, as alterações resolvidas foram adicionadas:

git add .

O merge foi finalizado com:

git commit

E a versão resultante foi enviada para o repositório remoto:

git push origin main
Resultado

Após a resolução, as alterações da branch react foram incorporadas à main, mantendo a versão desejada dos arquivos que apresentaram conflito.

O processo também serviu como primeiro contato prático do projeto com resolução manual de conflitos entre branches.

Aprendizados

Esse conflito ajudou a consolidar alguns conceitos importantes de Git utilizados no desenvolvimento do Aurora:

Um conflito não significa necessariamente que houve um erro; significa que o Git precisa de uma decisão humana sobre qual alteração preservar.
Durante um merge, ours e theirs dependem da branch em que o comando foi executado.
Antes de resolver um conflito, é importante identificar qual branch contém a versão que deve prevalecer.
Após resolver os arquivos, é necessário executar git add para informar ao Git que os conflitos foram tratados.
Pull Requests e proteção da main ajudam a reduzir integrações acidentais e tornam esse processo mais controlado.
Fluxo adotado posteriormente

Após essa experiência, o repositório passou a utilizar um fluxo mais controlado:

Branch de desenvolvimento
        ↓
     Commits
        ↓
  Pull Request
        ↓
     Revisão
        ↓
       main

A branch main também passou a possuir regras de proteção, fazendo com que novas alterações sejam integradas de maneira mais organizada durante o restante do desenvolvimento do Projeto Aurora.