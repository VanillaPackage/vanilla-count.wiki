# vanilla-count

Este package permite transcrever um número inteiro ou valor monetário por extenso.

## Atenção

Este é um package em desenvolvimento, portanto, não é recomendado a utilização em ambientes de produção.
Até sua versão final, sua utilização, métodos e resultados podem variar sem aviso prévio.

Se pretende utilizar este projeto em produção aguarde até a versão `0.2`. A partir desta versão, sua utilização, métodos e resultados não serão modificados, mas possívelmente melhorados. Caso haja recursos a serem removidos, por exemplo, só ocorrerá na próxima versão maior (`1.0`).

**Caso encontre algum problema neste package, utilize os seguintes canais:**

- Repositório oficial no [**BitBucket**](https://bitbucket.org/rentalhost/vanilla-count);
- Repositório oficial no [**Github**](https://github.com/VanillaPackage/vanilla-count);
- E-mail para [**David Rodrigues**](david.rodrigues@rentalhost.net) (david.rodrigues@rentalhost.net);

## Recursos

**Geral**

- Suporta as linguagens: português e inglês;
- Suporta as moedas: real e dólar;
- Suporta números longos;
- Suporta até decilhões (*com possibilidade de expansão*);

**Testes**

- Mais de 750 testes unitários;
- Código 100% analizado (*code-coverage*);
- Testes automatizados via TravisCI;

**Localização: Português**

- Contém 15 parâmetros de configurações;
- Suporta os gêneros: masculino e feminino;

**Localização: Inglês**

- Contém 13 parâmetros de configurações;
- Suporta configurar para diferentes padrões do idioma através das configurações;

# Instalação

Para instalar este package você deve usar `composer require rentalhost/vanilla-count`. 
Suporte a versão `5.5+` do PHP.

# Utilização

Há apenas uma classe principal que você precisará neste package, a classe `Count`.

Inicialize-a normalmente passando apenas o nome da localização que deseja utilizar (`portuguese` ou `english`). Opcionalmente, você pode passar configurações específicas destas localizações. Após inicializá-las, basta utilizar o método `spell($number)`. Este método é o principal responsável por transcrever um número por extenso.

    $count = new Count('portuguese');
    $count->spell(1337); 
    // ► mil, trezentos e trinta e sete

## Moedas

A transcrição de moedas é bem simples. Basta utilizar o próprio método `spell()` passando no segundo parâmetro o valor `Count::SPELLING_CURRENCY`.

    $count->spell(13.37, Count::SPELLING_CURRENCY); 
    // ► treze reais e trinta e sete centavos

## Localização

Você pode utilizar a localização para transcrever um número em um idioma específico, respeitando suas regras de escrita por extenso.

    // Português ► mil, cento e cinquenta e dois
    // Inglês    ► one thousand, one hundred fifty-two

Existe, porém, situações em que são necessários expressar moedas mantendo o idioma da aplicação. Nesse caso, basta utilizar a localização esperada do resultado e o tipo de moeda que será utilizado. A moeda será traduzida respeitando o idioma da aplicação.
    
    $count = new Count('portuguese', [ 'currency' => 'dollar' ]);
    $count->spell(5, Count::SPELLING_CURRENCY);
    // ► cinco dólares

Caso precise, porém, utilizar o idioma original da moeda, mesmo que a trascrição esteja em português, por exemplo, basta utilizar a opção `currencyLocale = null` (*null* fará com que utilize a localização padrão da moeda).
    
    $count = new Count('portuguese', [ 'currency' => 'dollar', 'currencyLocale' => null ]);
    $count->spell(5, Count::SPELLING_CURRENCY);
    // ► cinco dollars

## Português: utilização de gêneros

Em alguns casos a utilização de gêneros é importante. Para definir o gênero, basta definir a opção `gender` (disponível apenas para `portuguese`) para `Locale::GENDER_MALE` (*padrão*) ou `Locale::GENDER_FEMALE`.
    
    $count = new Count('portuguese', [ 'gender' => Locale::GENDER_FEMALE ]);
    $count->spell(201) . ' unidades disponíveis';
    // ► duzentas e uma unidades disponíveis

Outra configuração relevante é a inclusão do *um opcional* para o número *mil*, utilizando o booleano `includeOneThousand` (padrão *false*, omitir). Ativar este recursos fará com que o resultado seja: *um mil e duzentos*, ao invés de *mil e duzentos*, apenas.

## Inglês: diferentes formas de escrita

Em alguns locais ou situações, é importante definir como será o padrão da escrita por extenso. Para isso, há várias configurações disponíveis que flexibilizam esta função:

- `firstOneIdentifier` (*null*, *one*, *a* ou personalizado): permite configurar a identificação do número *um* quando ele faz parte da primeira parte do resultado (com exceção do próprio número *um*). Por padrão, utiliza-se o próprio *one*, mas em alguns casos é preferível a utilização do artigo *a*. Por exemplo: *a thousand, one hundred and one*.
- `hundredSeparator`: permite configurar o separador de centenas (padrão é *and*). Em algumas situações elas são omitidas (*null*): *a thousand, one hundred one*, ao invés de *a thousand, one hundred and one*.
- `compoundSeparator`: permite configurar o separador de números compostos. Por exemplo, o número *vinte e um* é escrito como *twenty-one*. Se você omitir esta informação (*null*) o resultado seria: *twenty one*.
- `defaultSeparator`: permite configurar o separador padrão para números altos. Por padrão, estes números são separados com uma *vírgula*. Mas você pode omitir (*null*), resultando em: *one thousand one hundred and one*, ao invés de *one thousand, one hundred and one*.
- `lastSeparator`: permite configurar o separador da última camada numérica. Por padrão, estes números são separados por *and*. Mas você pode omitir (*null*), resultando em: *one thousand one* ao invés de *one thousand and one*.

# Changelog

## [0.1.1] 2015-11-16

### Notificação

- **Atenção:** versão de desenvolvimento;
- Primeira versão publicada;
