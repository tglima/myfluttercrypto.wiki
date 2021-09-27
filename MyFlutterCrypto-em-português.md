**Read this page in English** by clicking [here](https://github.com/tglima/myfluttercrypto/wiki).

***
## O que é o MyFlutterCrypto?

É uma aplicação multiplataforma que permite criptografar e descriptografar textos de forma simples.

## Qual a utilidade do MyFlutterCrypto?

![Screenshot MyFlutterCrypto](https://github.com/tglima/myfluttercrypto/raw/main/docs/images/app_linux_desktop.png)

De forma bem simples, o MyFlutterCrypto utiliza uma palavra chave para embaralhar/desembaralhar o texto informado, essa palavra chave pode ser alterada nas configurações da aplicação. Sem a palavra chave exata não é possível desembaralhar o texto que foi embaralhado antes. Sempre que a aplicação é fechada a palavra chave volta para seu valor inicial, impedindo assim que descubram a palavra chave que você usa para embaralhar seus textos.

Exemplo de texto embaralho, utilizando a palavra chave padrão da aplicação: 

```
CcTtdGQydi6O9/ZvAN4oiPt4DyzSyMtgP5M7xEakIermDMZSjVc6/nWxAYvxpaL7fTjs9lhPBEZH6CpdJ2VSxg==
````

Ao desembaralharmos este texto ele ficará assim:

```
And ye shall know the truth, and the truth shall make you free.
```

## Onde baixar?
Atualmente a aplicação está disponível apenas para Windows(64 bits) e Linux(64 bits), mas em breve deve sair uma versão para Android. 
Clique no link abaixo correspondente a sua opção: 

* [Linux Desktop (64 bits)](https://github.com/tglima/myfluttercrypto/releases/download/v1.0.20210927/myfluttercrypto_linux_x64.tar.gz) 
* [Windows(64 bits) 7,8 e 10](https://github.com/tglima/myfluttercrypto/releases/download/v1.0.20210927/myfluttercrypto_win_x64.zip)

**Não é necessário instalar**, descompacte o pacote, clique no arquivo executável e pronto!

## Problemas conhecidos
Abaixo estão alguns problemas conhecidos e que serão corrigidos no futuros.

_**Aplicação não permite escrever palavras acentuadas**_

Esse problema tem relação com o framework Flutter que é usado como base para a aplicação, os desenvolvedores do Flutter já trabalham para corrigir este [problema](https://github.com/flutter/flutter/issues/75510). Para contornar isso, copie o texto acentuado e cole diretamente na aplicação.

_**Opção colar está em inglês**_

Ao clicar com o botão direito no campo para inserir o texto, a opção referente ao colar está escrito em inglês(paste). Em versões futuras planejo resolver este problema.

_**Aplicação não permite mudar para o idioma inglês**_

No momento ainda não é possível mudar o idioma da aplicação, mas em breve será.

_**Não funciona no meu Linux/Desktop**_

Caso a aplicação não funcione na sua distro Linux tente:

**Instale as bibliotecas:** 

Pode ser que você precise instalar as seguintes bibliotecas:

* libgtk-3-0
* libblkid1
* liblzma5

**Verificar permissão:** 

Verifique se o arquivo myfluttercrypto possui permissão de execução, abra a pasta com os arquivos da aplicação e execute o comando abaixo:

```sh
ls -l myfluttercrypto 
```

Para aprender mais sobre permissões de arquivos e pastas em linux leia este [artigo](https://wiki.archlinux.org/title/File_permissions_and_attributes_(Portugu%C3%AAs)).

**Execute pelo terminal:**

Abra um terminal dentro da pasta do aplicativo e digite:

```sh
./myfluttercrypto
```

## Informações para desenvolvedores

* Não esqueçam de favoritar esse projeto e me seguir aquin no Github.
* A aplicação utiliza o algoritmo AES para criptografar e descriptografar os textos. Para simplificar o desenvolvimento foi utilizado o pacote [encrypt](https://pub.dev/packages/encrypt).
* Devs, sintam-se a vontade para enviar pull-request de com sugestões, melhorias e correções.
* Encontrou um erro, abra uma [issue](https://github.com/tglima/myfluttercrypto/issues)
* Como mencionado no arquivo Readme.md o código fonte desta aplicação está sob [Licença MIT](https://github.com/tglima/myfluttercrypto/blob/main/LICENSE), mas sintam-se a vontade para fazer um fork do project. Me convidem depois para conhecer a aplicação de vocês.

