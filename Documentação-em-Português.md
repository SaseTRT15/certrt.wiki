#Documentação do CerTRT#

O CerTRT é um plugin do Moodle, baseado no plugin original de certificado do [Mark Nelson](https://moodle.org/plugins/mod_certificate). Nessa nova versão adicionamos um novo layout (TRT) que cria um certificado com duas páginas (A4 somente), para que seja possível criar um certificado com frente e verso. Além disso, o texto do certificado pode ser modificado em "Opções de Texto" onde "Texto Padrão" ao invés de modificar o campo de aasinatura é usado para se alterar o texto da página principal do certificado. O modelo TRT aceita uma imagem lateral, chamada de imagem de coluna e por esse motivo, todo o texto do certificado é levemente deslocado para a direita. Para facilitar as edições do layout, incluimos um botão de pré-visualização. Esta pre-visualização também pode ser compartilhanda através da url.

Principais mudanças em relação ao original:

* Um novo campo para customizar a segunda página do certificado.
* Opções para imprimir automaticamente assuntos, notas e professores do curso na parte de trás do certificado.
* Um novo campo de imagem, "imagem coluna" que pode ser colocada à direita do certificado.
* Um botão "pre-visualizar" nas "Opções de Design" para facilitar a escolha do layout.
* Um novo layout pré-configurado que faz uso dessas novas funcionalidades.

##Instalação##

Para instalar o plugin, faça o download do zip deste repositório. Utilize este zip para instalar o plugin em _Administração do site > Plugins > Instalar plugins_


##Configurações##

Ao adicionar um certificado ao seu curso, você pode customizar seu conteúdo e aparência em Editar Configurações:

* **Geral** - Configure o nome do certificado e introdução aqui.
* **Opções de edição** - É possível modificar as opções de entrega de e-mail e se o certificado será armazenado ou não.
* **Opções de Texto** - Nesta página é possível editar a maioria do texto que aparece no certificado. É aqui também que estão a caixa de edição do verso do certificado e demais funcionalidades que foram adicionadas. Lembrando que essas funcionalidades funcionam em conjunto com o tipo de certificado "TRT15".
* **Opções de design** - Aqui é possível editar o visual do certificado: bordas, assinaturas, orientação do papel, entre outros. Para utilizar novas assinaturas/bordas/etc, é necessário fazer o upload das imagens através das configurações de administração do plugin.

##Customizando o certificado##

É possível customizar o verso do certificado na aba Opções de Texto, em Editar Configurações. Há um editor de texto simples com o conteúdo do verso do certificado:

![](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1760/verso_certificado.png)

Ainda em Opções de Texto, é possível selecionar opções para imprimir carga horária, professores, e resultados do curso:

![](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1760/opcoes_verso2.png)

##Novo Layout(TRT)##
Esse é um exemplo do novo layout incluso no pacote do plugin:

![](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1760/certificado3.png)