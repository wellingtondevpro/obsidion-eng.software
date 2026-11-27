---
title: "Padrões de Projeto Criacionais (Singleton, Factory, Builder)"
aliases:
  - "Padrões Criacionais"
  - "Singleton"
  - "Factory Method"
  - "Builder"
  - "GoF Criacionais"
tags:
  - design-patterns
  - padroes-criacionais
  - singleton
  - factory-method
  - builder
  - java
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Padrões de Projeto Criacionais (Singleton, Factory, Builder)

> [!abstract] Resumo
> **Padrões Criacionais** (GoF) abstraem e controlam o processo de instanciação de objetos, desacoplando quem usa uma instância de como ela é construída. Em Java e Spring Boot, os três padrões essenciais são **Singleton** (instância única), **Factory Method** (criação polimórfica) e **Builder** (montagem segura passo a passo).

Parte de: [[Arquitetura e Design de Software (MOC)]]

## Objetivos de aprendizagem

Ao estudar este material, você deverá ser capaz de:
- Explicar a intenção, a estrutura e os *trade-offs* de **Singleton**, **Factory Method** e **Builder**.
- Distinguir o **Singleton GoF** (estático) do [[Escopos de Beans no Spring|escopo `singleton` do Spring]] e de entidades `@Entity` JPA.
- Implementar Singletons *thread-safe* em Java (e saber quando evitá-los em favor de injeção de dependências).
- Aplicar **Factory Method** e *Static Factory Methods* para reduzir acoplamento e respeitar OCP.
- Projetar **Builders** imutáveis que validam invariantes no método `build()`, evitando *over-engineering*.

## Conceito e Funcionamento

### 1. Singleton
Garante que uma classe possua apenas **uma única instância** e fornece um ponto global de acesso.
- **Implementações *thread-safe* em Java**:
  - **`enum` Singleton** (recomendado por Joshua Bloch): protege automaticamente contra concorrência, serialização e *reflection*.
  - ***Initialization-on-Demand Holder***: usa uma classe estática interna carregada de forma *lazy* e garantidamente *thread-safe* pela JVM.
  - ***Double-Checked Locking***: requer `volatile` no campo estático para evitar leitura de objeto parcialmente construído.
- **Distinção crítica em Java/Spring**:
  - **Singleton GoF**: 1 instância por *ClassLoader* acessada via método estático (`getInstance()`), criando estado global oculto e dificultando testes.
  - **Bean `singleton` no Spring**: 1 instância por `ApplicationContext`, gerenciada pelo container e injetada via construtor — testável e desacoplada.
  - **Entidade `@Entity` JPA**: **nunca é Singleton**; cada linha carregada do banco produz uma instância distinta com seu próprio estado.

### 2. Factory Method (e *Static Factory Methods*)
Define uma interface/método para criar objetos, deixando para subclasses ou fábricas especializadas a decisão de qual classe concreta instanciar.
- O cliente programa para o **contrato** (`Exportador`), nunca para `new ExportadorPdf()`.
- Em Java moderno, combine com **Static Factory Methods** (ex.: `LocalDate.of(...)`, `List.of(...)`) para dar nomes expressivos a construtores e encapsular escolhas de implementação.

### 3. Builder
Separa a construção de um objeto complexo da sua representação final, resolvendo o ***Telescoping Constructor Antipattern*** (construtores com 6+ parâmetros opcionais do mesmo tipo fáceis de inverter).
- Mantém o produto final **imutável** (`private final`) e concentra validações de invariantes antes da entrega no método `build()`.

```mermaid
classDiagram
    class Exportador {
        <<interface>>
        +exportar(RelatorioConfig config) byte[]
    }
    class ExportadorPdf {
        +exportar(RelatorioConfig config) byte[]
    }
    class ExportadorCsv {
        +exportar(RelatorioConfig config) byte[]
    }
    class ExportadorFactory {
        +criar(Formato formato) Exportador
    }
    class RelatorioConfig {
        -String titulo
        -boolean incluirCabecalho
        -List~String~ colunas
        +builder(String titulo) Builder
    }
    class Builder {
        +incluirCabecalho(boolean ativo) Builder
        +adicionarColuna(String coluna) Builder
        +build() RelatorioConfig
    }

    Exportador <|.. ExportadorPdf
    Exportador <|.. ExportadorCsv
    ExportadorFactory ..> Exportador : "cria"
    RelatorioConfig *-- Builder
    Exportador ..> RelatorioConfig : "consome"
```

### Comparativo entre os padrões criacionais

| Padrão | Problema que resolve | Quando usar | Armadilha principal | Alternativa moderna (Java 21 / Spring) |
| :--- | :--- | :--- | :--- | :--- |
| **Singleton** | Coordenar recurso único compartilhado | Recursos *stateless* ou coordenadores globais fora de DI | Estado mutável concorrente, acoplamento oculto (*variável global*) | [[Escopos de Beans no Spring|Bean `singleton`]] injetado pelo Spring |
| **Factory Method** | Acoplamento ao `new` de implementações variáveis | Seleção de implementação baseada em tipo, config ou contexto | Fábrica virar um `switch` gigante violando OCP | `Map<Enum, Supplier<T>>` ou injeção polimórfica no Spring |
| **Builder** | Construtores com muitos parâmetros opcionais | Objetos imutáveis com 4+ parâmetros opcionais/combináveis | *Over-engineering* em classes pequenas ou falta de validação no `build()` | `record` + *Static Factory Methods* para objetos simples |

> [!warning] Singleton com estado mutável em produção
> Guardar caches sem limite ou atributos mutáveis de usuário em um Singleton (GoF ou `@Service` do Spring) gera ***race conditions***, corrupção silenciosa de dados entre requisições concorrentes e *memory leaks*. Singletons devem ser preferencialmente *stateless* ou usar estruturas concorrentes seguras (`ConcurrentHashMap`) com políticas de evicção.

> [!tip] Quando NÃO usar Builder
> Se uma classe possui apenas 2 ou 3 campos obrigatórios, um `record` com *compact constructor* ou *static factory method* é muito mais legível, seguro em tempo de compilação e livre de *boilerplate*.

## Exemplo prático na Engenharia de Software

Implementação em **Java 21** combinando **Builder imutável com validação**, **Factory extensível via `Map<Enum, Supplier>`** e contraste com **Singleton seguro**:

### 1. Builder imutável com invariantes e cópia defensiva

```java
package com.exemplo.relatorios;

import java.util.*;

public final class RelatorioConfig {
    private final String titulo;
    private final boolean incluirCabecalho;
    private final String separador;
    private final List<String> colunas;

    private RelatorioConfig(Builder builder) {
        this.titulo = builder.titulo;
        this.incluirCabecalho = builder.incluirCabecalho;
        this.separador = builder.separador;
        this.colunas = List.copyOf(builder.colunas); // Cópia defensiva imutável
    }

    public static Builder builder(String titulo) {
        return new Builder(titulo);
    }

    public String titulo() { return titulo; }
    public boolean incluirCabecalho() { return incluirCabecalho; }
    public String separador() { return separador; }
    public List<String> colunas() { return colunas; }

    public static final class Builder {
        private final String titulo; // Obrigatório já exigido no construtor do Builder
        private boolean incluirCabecalho = true;
        private String separador = ";";
        private final List<String> colunas = new ArrayList<>();

        private Builder(String titulo) {
            if (titulo == null || titulo.isBlank()) {
                throw new IllegalArgumentException("Título do relatório é obrigatório.");
            }
            this.titulo = titulo.trim();
        }

        public Builder incluirCabecalho(boolean incluirCabecalho) {
            this.incluirCabecalho = incluirCabecalho;
            return this;
        }

        public Builder separador(String separador) {
            this.separador = Objects.requireNonNull(separador, "Separador não pode ser nulo.");
            return this;
        }

        public Builder adicionarColuna(String coluna) {
            if (coluna == null || coluna.isBlank()) {
                throw new IllegalArgumentException("Nome da coluna inválido.");
            }
            this.colunas.add(coluna.trim());
            return this;
        }

        public RelatorioConfig build() {
            if (colunas.isEmpty()) {
                throw new IllegalStateException("Relatório precisa ter ao menos uma coluna.");
            }
            return new RelatorioConfig(this);
        }
    }
}
```

### 2. Factory polimórfica desacoplada

```java
package com.exemplo.relatorios;

import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.function.Supplier;

public enum FormatoExportacao { PDF, CSV }

public interface Exportador {
    byte[] exportar(RelatorioConfig config);
}

class ExportadorCsv implements Exportador {
    @Override
    public byte[] exportar(RelatorioConfig config) {
        String cabecalho = String.join(config.separador(), config.colunas());
        return cabecalho.getBytes(StandardCharsets.UTF_8);
    }
}

class ExportadorPdf implements Exportador {
    @Override
    public byte[] exportar(RelatorioConfig config) {
        return ("PDF:" + config.titulo()).getBytes(StandardCharsets.UTF_8);
    }
}

public class ExportadorFactory {
    private final Map<FormatoExportacao, Supplier<Exportador>> criadores;

    public ExportadorFactory() {
        this.criadores = Map.of(
                FormatoExportacao.CSV, ExportadorCsv::new,
                FormatoExportacao.PDF, ExportadorPdf::new
        );
    }

    public Exportador criar(FormatoExportacao formato) {
        Supplier<Exportador> supplier = criadores.get(Objects.requireNonNull(formato, "Formato obrigatório."));
        if (supplier == null) {
            throw new IllegalArgumentException("Formato não suportado: " + formato);
        }
        return supplier.get();
    }
}
```

### 3. Singleton *thread-safe* em Java puro (quando fora de um container DI)

```java
// Recomendado por Joshua Bloch: imune a reflection, serialização e race conditions
public enum RegistroMetricasSingleton {
    INSTANCIA;

    public void registrar(String evento) {
        // Operação thread-safe (ex.: LongAdder / ConcurrentHashMap)
    }
}
```

**Decisões arquiteturais:**
- Parâmetros obrigatórios (`titulo`) vão no construtor do `Builder`, garantindo feedback já em tempo de compilação; invariantes compostas (`colunas` não vazia) são checadas em `build()`.
- `ExportadorFactory` usa `Map<FormatoExportacao, Supplier<Exportador>>` em vez de método estático com `if/else`, facilitando injeção de dependência e testes.
- Em projetos Spring Boot, prefira injetar beans `singleton` em vez de criar Singletons estáticos manuais.

## Segurança, Confiabilidade e Boas Práticas

- **Singleton e testabilidade**: Singletons estáticos (`Config.getInstance()`) introduzem acoplamento oculto (semelhante ao [[Service Locator]]) e vazam estado entre testes executados em paralelo. Prefira injeção via construtor.
- **Builders não devem ser compartilhados entre threads**: um `Builder` é mutável por natureza; crie uma nova instância a cada montagem.
- **Atenção ao `@Builder` do Lombok em `@Entity`**: pode gerar construtores incompatíveis com o JPA ou pular validações de domínio; quando usar, valide invariantes explicitamente.
- **Falhe rápido (*Fail-Fast*)**: valide argumentos nulos ou inválidos na criação do objeto, nunca minutos depois quando o objeto já trafegou por várias camadas.

## Testes

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CriacionaisTest {

    @Test
    void builderDeveFalharQuandoNenhumaColunaForInformada() {
        var builder = RelatorioConfig.builder("Vendas Mensais");
        assertThrows(IllegalStateException.class, builder::build);
    }

    @Test
    void builderDeveGarantirImutabilidadeAposConstrucao() {
        RelatorioConfig config = RelatorioConfig.builder("Vendas")
                .separador(",")
                .adicionarColuna("Produto")
                .build();

        assertEquals(",", config.separador());
        assertThrows(UnsupportedOperationException.class, () -> config.colunas().add("Extra"));
    }

    @Test
    void factoryDeveRetornarImplementacaoCorretaParaCadaFormato() {
        ExportadorFactory factory = new ExportadorFactory();
        assertInstanceOf(ExportadorCsv.class, factory.criar(FormatoExportacao.CSV));
        assertInstanceOf(ExportadorPdf.class, factory.criar(FormatoExportacao.PDF));
        assertThrows(NullPointerException.class, () -> factory.criar(null));
    }
}
```

## Checklist

- [ ] Singleton estático evitado quando o container IoC (Spring) já gerencia o ciclo de vida.
- [ ] Beans e Singletons mantidos *stateless* (ou rigorosamente sincronizados) em ambientes concorrentes.
- [ ] Entidades JPA nunca tratadas como Singletons.
- [ ] *Factories* retornam contratos (`interface`) em vez de tipos concretos.
- [ ] Parâmetros obrigatórios exigidos no construtor do `Builder` e invariantes validadas em `build()`.
- [ ] Coleções montadas pelo `Builder` copiadas defensivamente (`List.copyOf`).
- [ ] Uso de `Builder` reservado a objetos com múltiplos parâmetros opcionais (sem *over-engineering*).

## Glossário

- **Telescoping Constructor**: antipadrão de criar vários construtores sobrecarregados com número crescente de parâmetros opcionais.
- **Initialization-on-Demand Holder**: idioma Java que usa uma classe estática aninhada para inicialização *lazy* e *thread-safe* de um Singleton sem custo de sincronização.
- **Static Factory Method**: método estático nomeado (ex.: `Optional.of`, `Dinheiro.brl`) que encapsula a criação de instâncias com mais clareza que um construtor.
- **Race Condition**: falha de concorrência onde o resultado depende da ordem imprevisível de execução entre múltiplas threads sobre estado compartilhado.
- **Estado Compartilhado Mutável**: dados modificáveis acessíveis simultaneamente por várias threads, principal fonte de bugs em Singletons.

## Conexões

- [[Escopos de Beans no Spring]] — compara o escopo `singleton` do Spring com `prototype`, `request` e `session`.
- [[Spring Beans]] — explica como o container instancia e gerencia objetos no lugar de fábricas manuais.
- [[Injeção de Dependências no Spring]] — alternativa limpa ao Singleton global e ao acoplamento a `new`.
- [[Service Locator]] — antipadrão relacionado ao acesso global estático de dependências.
- [[Interfaces e Polimorfismo em Java]] — base para retornos polimórficos de *Factories*.
- [[Princípios SOLID]] — *Factory Method* reforça SRP, OCP e DIP.
- [[Padrões de Projeto Comportamentais e DAO (Strategy, Observer, DAO)]] — complementam os criacionais na variação de comportamento e persistência.

## Referências

- **Gamma, Erich; Helm, Richard; Johnson, Ralph; Vlissides, John.** *Design Patterns: Elements of Reusable Object-Oriented Software* (GoF). Addison-Wesley, 1994.
- **Bloch, Joshua.** *Effective Java* (3rd ed.), Itens 1, 2 e 3. Addison-Wesley, 2018.
- **Refactoring.Guru.** *Creational Design Patterns* — https://refactoring.guru/design-patterns/creational-patterns
- **Spring.** *Bean Scopes — Spring Framework Documentation* — https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html
