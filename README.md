<div align="center">

# 🌐 Simulador de redes com ns-3

**Guia de instalação, configuração e primeiros testes do ns-3 e do NetAnim no Lubuntu.**

![Lubuntu](https://img.shields.io/badge/SO-Lubuntu-0078D4?logo=lubuntu&logoColor=white)
![ns-3](https://img.shields.io/badge/ns--3-3.48-2C3E50)
![VirtualBox](https://img.shields.io/badge/Ambiente-VirtualBox-183A61?logo=virtualbox&logoColor=white)

</div>

---

## 📌 Sobre o projeto

O **ns-3** foi apresentado durante o curso de Tecnologia em Redes de Computadores. A partir desse contato, decidi preparar este tutorial para documentar a instalação e os primeiros testes da ferramenta.

Para realizar os procedimentos, utilizei o **Lubuntu 26.04** e o **ns-3.48**, executados em uma máquina virtual no **VirtualBox**.

Como o material disponibilizado no curso utiliza versões mais antigas do Linux e do ns-3, além de apresentar a ferramenta Bake, que não faz parte do procedimento utilizado neste tutorial, resolvi documentar uma instalação baseada em versões mais recentes.

> 💡 Este repositório reúne os procedimentos que executei durante a preparação do ambiente. As capturas de tela ajudam a acompanhar cada etapa.

## 📚 Sumário

- [🔄 Atualização do sistema](#-atualização-do-sistema)
- [🧰 Preparação do ambiente](#-preparação-do-ambiente)
- [📦 Download do ns-3](#-download-do-ns-3)
- [⚙️ Compilação e testes do ns-3](#️-compilação-e-testes-do-ns-3)
- [🧪 Testando os exemplos](#-testando-os-exemplos)
- [🎞️ Download do NetAnim](#️-download-do-netanim)
- [🔧 Compilação e inicialização do NetAnim](#-compilação-e-inicialização-do-netanim)
- [🖥️ Configuração do NetAnim](#️-configuração-do-netanim)
- [▶️ Abrindo a animação no NetAnim](#️-abrindo-a-animação-no-netanim)
- [🔗 Referências](#-referências)

---

## 🔄 Atualização do sistema

Antes de iniciar a instalação do ns-3, atualizei os pacotes do sistema.

```bash
sudo apt updade
sudo apt upgrade
```

<img width="1920" height="970" alt="Update e Upgrade" src="https://github.com/user-attachments/assets/9be1ccc8-a825-4029-b4ec-2a417a8bf06f" />

## 🧰 Preparação do ambiente

Para as versões **ns-3.36 e posteriores**, instalei os seguintes pacotes:

```bash
sudo apt install g++ python3 cmake ninja-build git
sudo apt install ccache`
sudo apt install clang-format clang-tidy
sudo apt install gdb valgrind
```

Para executar o **NetAnim**, também instalei os pacotes necessários:

```bash
sudo apt install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools
```

📖 **Documentação de referência:** [Requisitos de instalação do ns-3.48](https://www.nsnam.org/docs/release/3.48/installation/html/linux.html#requirements).

## 📦 Download do ns-3

Nesta etapa, baixei o arquivo compactado do ns-3, que contém os arquivos necessários para a instalação.

```bash
cd 
mkdir tarballs
cd tarballs
wget http://www.nsnam.org/release/ns-allinone-3.48.tar.bz2
tar xjf ns-allinone-3.48.tar.bz2
```

## ⚙️ Compilação e testes do ns-3

Dentro da pasta extraída do ns-3, executei os seguintes comandos para configurar, compilar e testar a instalação:

```bash
./ns3 configure --enable-examples --enable-tests
./ns3 build
./test.py
```

**Resultado da compilação:**

<img width="1918" height="946" alt="build" src="https://github.com/user-attachments/assets/d8481c32-e983-47ea-85c4-a77e65ba3fa7" />

**Resultado dos testes:**

<img width="1874" height="952" alt="test" src="https://github.com/user-attachments/assets/10d86a8b-3477-4017-9ff1-20ba668a85b5" />

## 🧪 Testando os exemplos

Após a compilação, realizei testes com os exemplos `hello-simulator.cc` e `first.cc`.

**Exemplo `hello-simulator.cc`:**

<img width="1912" height="974" alt="Hello simulator" src="https://github.com/user-attachments/assets/755defeb-3aee-43f5-a4b0-705aff4c3a3d" />

**Exemplo `first.cc`:**

<img width="1918" height="975" alt="first cc" src="https://github.com/user-attachments/assets/b6e99b95-b311-408e-84da-d59c98831d0d" />

## 🎞️ Download do NetAnim

Para obter o código-fonte do NetAnim, instalei o Mercurial e utilizei o comando `hg clone`:

```bash
sudo apt install mercurial 
hg clone http://code.nsnam.org/netanim
```

## 🔧 Compilação e inicialização do NetAnim

Dentro do diretório do NetAnim, executei os comandos abaixo para limpar arquivos de compilações anteriores, gerar os arquivos de compilação e compilar o programa:

```bash
cd netanim
make clean
qmake NetAnim.pro
make
```

## 🖥️ Configuração do NetAnim

Para preparar uma simulação e visualizar sua animação no NetAnim, realizei os seguintes procedimentos:

1. Copiei o arquivo `first.cc`, localizado na pasta `examples`, para a pasta `scratch`.
2. Renomeei a cópia para `myfirst.cc`.
3. Editei o arquivo `myfirst.cc`, adicionando ao cabeçalho do código a seguinte linha:

   ```cpp
   #include "ns3/netanim-module.h"
   ```

4. Antes de `Simulator::Run();`, adicionei a seguinte instrução:

   ```cpp
   AnimationInterface anim ("animation.xml")
   ```

O procedimento de edição do arquivo `myfirst.cc` está descrito na [documentação do NetAnim](https://www.nsnam.org/wiki/NetAnim_3.108#Prerequisites).

Depois de editar o arquivo, executei:

```bash
./ns3 run myfirst.cc
```

Esse procedimento gera um arquivo `.xml` com os dados da animação. Neste exemplo, o arquivo foi nomeado como `animation.xml`.

## ▶️ Abrindo a animação no NetAnim

Para abrir o NetAnim, acesse pelo terminal a pasta em que o programa foi instalado e execute:

```bash
./NetAnim
```

Em seguida, basta localizar e importar o arquivo `.xml` gerado na etapa anterior para visualizar a animação.

**Animação aberta no NetAnim:**

<img width="1920" height="971" alt="xml myfirst cc" src="https://github.com/user-attachments/assets/ef5add71-b9fd-4c36-b561-da6cacb71b32" />

---

## 🔗 Referências

- [Documentação oficial do ns-3.48](https://www.nsnam.org/docs/release/3.48/installation/html/index.html)
- [NetAnim — pré-requisitos e configuração](https://www.nsnam.org/wiki/NetAnim_3.108#Prerequisites)
- [ns-3.48 — requisitos de instalação no Linux](https://www.nsnam.org/docs/release/3.48/installation/html/linux.html#requirements)

---

<div align="center">

📝 **Projeto desenvolvido para fins de estudo e prática em redes de computadores.**

</div>
