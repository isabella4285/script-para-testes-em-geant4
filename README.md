# geant4-auto-build
Script em Bash que copia, configura, compila e executa um exemplo do Geant4 com um único comando: 
`./g4run.sh exemplo`

**Requisitos:**
1. Linux (testado no Ubuntu 24 com Geant4 11.3.2)
2. Geant4 já compilado e instalado, com o código-fonte de exemplos disponível
3. `bash`, `cmake`, `make`, `g++` e `find` (GNU)
4. ambiente gráfico, se o exemplo abrir janela (Qt/OpenGL)

**Instalação:**
`git clone https://github.com/isabella4285/geant4-auto-build.git`\
`cd g4run`\
`chmod +x g4run.sh`

**Configuração:**
No início do `g4run.sh` há 3 variáveis, ajuste para a sua máquina:
`G4SRC` -> pasta com os exemplos originais (padrão: `"$HOME/geant4/geant4-v11.3.2/examples"`)\
`G4INST` -> pasta onde o Geant4 está instalado (padrão: `"$HOME/geant4/geant4-v11.3.2-install"`)\
`WORK`  -> pasta onde ficam as suas cópias e os builds (padrão: `"$HOME/work"`)\

Para editar, digitar o comando: `nano g4run.sh`
No caso de sobrescrever os valores só para uma execução, sem editar o arquivo:\ `WORK=$HOME/work_exemplo\ ./g4run.sh B5_exemplo`

Em suma, a estrutura criada pelo `g4run.sh` pela primeira vez com um exemplo é a seguinte:

~/work/\
|- B1/ #cópia do exemplo \
|---- B1-build/ #arquivos de compilação e executável

Os exemplos originais em `G4SRC` nunca são modificados.

_**Problemas comuns e evitáveis:**_

- _**A janela abre preta ou transparente.**_ O script já evita esse problema definindo `XDG_SESSION_TYPE=x11`, portanto, se o problema ainda ocorrer, confira se você está em uma sessão gráfica.

- _**É uma pasta agrupadora.**_ Algumas pastas possuem exemplos a, b, etc., e, por isso, não vão e nem podem funcionar imediatamente. Use um dos nomes listados na mensagem de erro (por exemplo, `B3a`).

- _**Nome do exemplo não encontrado.**_ O nome está errado ou o `G4SRC` aponta para uma pasta errada; confira com `ls "$G4SRC"`.

- _**Erro no source do geant4.sh.**_ `G4INST` está errado ou o Geant4 não foi instalado (`make install`). Confira se existe `"$G4INST/bin/geant4.sh"`.

- _**Erro do cmake em exemplo antigo.**_ Versões antigas do Geant4 (como a 11.1.0) podem falhar com _CMake 4.x_. Use uma versão recente do Geant4 (de preferência a usada aqui) ou um _CMake 3.x_.

- _**Compilação lenta ou travando o computador.**_ O script usa `make -j4`. Em máquinas com poucos núcleos ou pouca RAM, troque por `-j2` ou `-j1`.

- _**Executável não encontrado, ou o executável errado abriu.**_ O script roda o primeiro executável que encontra na pasta de build. Se houver mais de um, execute manualmente (dependendo do exemplo, sem argumentos abre o modo interativo/Qt e com uma macro roda em lote, como `./nomeDoExecutavel run.mac`):

cd ~/work/NOME-build
./nomeDoExecutavel
