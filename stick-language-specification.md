# Stick Language Specification

**Version:** 1.0.0  
**Status:** Pre-release — Working Draft (v1.0.0)  
**Inital Creation:** 28 September 2026  
**Latest Update:** 27 November 2026  
**Category:** Declarative UI composition language  
**Stick spec extension:** `.stick`  
**Intended audience:** Designers, product managers, developers, coding agents, and implementers of Stick-compatible systems

> **Foundational principle:** Strict structure, flexible meaning.

## Abstract

Stick is a declarative language for specifying user-interface compositions using reusable components. It is intended to work alongside an existing design system, whose reusable components are made available to authors and interpreters as a **component library**.

Stick specs can be authored and structurally parsed without access to a component library. **Implementing** a composition, however, requires resolving its component references against an available component library and obtaining access to the corresponding component implementations. Unavailable, incompatible, or ambiguous references MUST be reported rather than silently replaced.

Stick lets human and agentic authors express intended hierarchy, layout, content, conditions, named views, responsive variations, and interaction outcomes without prescribing framework-specific implementation. It combines explicit structural constraints with concise **semantic hints** interpreted from the component library, application code, project conventions, and surrounding authoring context.

The language promotes **composition and reuse rather than invention**. Stick specs are portable plain text, designed for concise authoring (without presuming measured model-token savings), and independent of programming frameworks, component libraries, styling systems, and coding-agent products.

---

## 1. Introduction

### 1.1 Purpose

Modern applications use reusable components, but communicating how to assemble them often requires screenshots, design files, lengthy prose, or framework-specific code. Prose can obscure hierarchy; screenshots do not fully express behavior; implementation code requires technical decisions that may be premature.

Stick provides a structured, readable way to identify existing building blocks and their relationships while leaving appropriate implementation details to contextual interpretation.

**Naming:** *Stick* names the language; a `.stick` file is a *Stick spec*; this definition is the *Stick Language Specification*. The project's website is **<https://sticklang.com>**. The website address is project metadata, not part of the language syntax.

### 1.2 Goals

Stick is designed to:

1. Make component-based UI specifications accessible to technical and non-technical authors.
2. Express hierarchy and composition more precisely than unrestricted prose.
3. Promote and constrain implementation toward reuse of existing library components.
4. Preserve explicit component choices, ordering, conditions, and author intent.
5. Let interpreters infer suitable implementation details from project context.
6. Remain framework-independent and portable as a text format.
7. Support incomplete or evolving Stick specs without mandatory implementation-level detail.
8. Avoid becoming a general-purpose programming language.

These are design goals, not requirements imposed individually on every Stick spec.

### 1.3 Non-goals

Stick does not define components. It is not a design system, renderer, runtime UI protocol, styling language, general-purpose programming language, mandatory data-binding language, packaging system, visual design-file format, or agent communication protocol. It does not define universal business logic, a specific implementation strategy, or a standard component API.

Structural validity does not guarantee that the specified components are available in any particular project.

### 1.4 Foundational principle

**Strict structure, flexible meaning.**

Stick makes specified component identity, hierarchy, ordering, and native constructs explicit. It permits contextual interpretation of content, properties, data, layout implementation, and behavior. Semantic flexibility MUST NOT be treated as permission to disregard explicit author constraints.

## 2. Conventions and terminology

### 2.1 Requirement words

**MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** have the meanings described by BCP 14 (RFC 2119 and RFC 8174) only when written in uppercase.

### 2.2 Normative status

Sections **1–15** are normative except where explicitly marked informative. Sections **16–18** are informative examples and rationale. Section **19** contains normative and informative references as indicated. Examples embedded in normative sections illustrate the rules but do not override them.

### 2.3 Definitions

- **Stick:** The declarative language defined by this specification.
- **Stick spec:** A source file written in Stick, conventionally using the `.stick` extension. A Stick spec can contain a named composition or a contextual snippet.
- **Stick Language Specification:** This definition of the Stick language and its interpretation requirements.
- **Composition:** A structured description of a user interface or portion of one.
- **Named composition:** A composition introduced by a top-level name, potentially describing a new component or interface to implement.
- **Composition snippet:** A partial composition interpreted within an authoring or application context, without declaring a new named component.
- **Composition root:** The top-level structural node of a named composition or the first applicable node of a snippet. A snippet MAY have multiple top-level nodes.
- **Component:** A reusable UI building block identified by a component reference. It need not be available when a Stick spec is authored or parsed; it MUST be resolved from the target component library for faithful implementation.
- **Component library:** The authoritative source of available reusable components, their identities, documented contracts, composition conventions, and means of locating their implementations.
- **Component reference:** A name indicating an existing component intended for reuse.
- **Native construct:** A Stick-defined structural construct prefixed with `@`.
- **Structural node:** A component reference or native construct occupying a position in a composition hierarchy; a named composition root is also a structural node.
- **Context:** Available component documentation, application code and types, project conventions, surrounding composition, and explicit author instructions, including relevant context supplied to an agent.
- **Semantic hint:** Context-dependent information conveying intended content, properties, presentation, data, conditions, or behavior, without requiring an expression language.
- **Data hint:** A semantic hint describing data intended for a component or composition, such as `task.title` or `current task title`.
- **Property hint:** A semantic hint inside parentheses describing intended configuration, such as `variant: secondary` or the shorthand `secondary`.
- **Literal string:** An entire content value delimited by double quotation marks, whose text is to be preserved after interpreting defined escapes.
- **Action description:** A semantic hint following `->` that describes a trigger, intended outcome, or ordered workflow.
- **Interpreter:** A person or automated system interpreting Stick for implementation.
- **Explicit constraint:** An authored component choice, structure, order, property hint, condition, view, or outcome that must be taken into account.
- **Inferred detail:** An implementation decision obtained from context rather than explicitly prescribed.
- **Application view:** A named alternative interface state introduced by `@View`.
- **Viewport condition:** A condition referencing project-defined responsive contexts or breakpoints.

A **data hint** and a **property hint** are kinds of semantic hints. A fully quoted **literal string** is a distinct kind of content value. Quoted phrases embedded *within* a semantic hint do not make the whole hint a literal string.

## 3. Language model

### 3.1 Named compositions and contextual snippets

A **named composition** begins with a top-level composition identifier and defines the intended interface or reusable component:

```stick
TodoApp
  AppHeader
  @Row
    NavigationSidebar
    TaskList
```

A **composition snippet** describes part of an interface without declaring a new named component:

```stick
@Row(gap: 2)
  Checkbox(label: task.title)
  Text: task.title
  IconButton(icon: chevron-right, label: "Open task")
```

A standalone Stick spec SHOULD use a single named composition root. A snippet MAY begin with a native construct or an existing component reference, and MAY contain multiple top-level nodes when their placement is clear from context. There is **no `@Fragment` construct** in Stick 1.0.

An interpreter MUST distinguish an intended new named composition from a contextual snippet using the available authoring context. Where that distinction materially affects implementation and is unclear, the interpreter MUST report the ambiguity.

### 3.1.1 Named composition root interface

A named root MAY carry property hints or a content/data hint describing its intended external interface:

```stick
TodoApp(tasks, onComplete)
  @Each(tasks)
    TodoItem
      -> onComplete for current task
```

Such hints MAY suggest inputs, callbacks, configuration, layout requirements, or supplied data. They do **not** define a mandatory type system or framework-specific function signature. The interpreter SHOULD resolve them using project context and MUST preserve consequential explicit intent or report conflicts.

Root-level layout hints are permitted without adding an unnecessary layout wrapper:

```stick
TodoApp(minHeight: viewport)
  AppHeader
  @Row
    NavigationSidebar
    @Column(gap: 4)
      DashboardOverview
      TaskComposer
      TaskList
```

### 3.1.2 Stick specs and file naming

A file written in Stick is a **Stick spec**. The conventional extension is `.stick` (for example, `TodoApp.stick`). A Stick spec contains source-language composition instructions rather than executable application code; its filename does not determine which UI framework implements it.

The **Stick Language Specification** is the definition of this language. The words *Stick* and *Stick spec* MUST NOT be used interchangeably in conformance statements: a language rule belongs to Stick, while a structurally valid or implemented composition belongs to a Stick spec. Plain-text snippets embedded in a ticket, chat, or editor MAY use Stick syntax without being stored in a `.stick` file.

### 3.2 Library-first composition and reuse

Authors SHOULD choose referenced components from the target project's component library. Projects SHOULD make component identity, properties, and composition conventions discoverable.

An interpreter MUST reuse explicitly referenced library components. It MUST NOT silently recreate or substitute them with custom or merely visually similar implementations. An unresolved, incompatible, or ambiguous reference MUST be reported.

The interpreter MAY create the named composition being requested and MAY compose existing components. Additional reusable components MAY be created only when explicitly authorized by the author or an applicable project convention; they MUST NOT silently replace explicitly named library components.

Native constructs such as `@Row` and `@Grid` describe composition intent, not component identities. Their implementation MAY use library components, existing layout utilities, styling conventions, or framework-native structures as appropriate. Project instructions (for example, `CLAUDE.md` or `AGENTS.md`) MAY guide such implementation, but MUST NOT override an explicit library component selection silently.

### 3.3 Structural and semantic information

Structure determines **what is included, how nodes nest, and their ordering**; semantic hints describe intended use:

```stick
@Row
  Icon: current item's icon
  Text: current item's title
  Checkbox
    -> toggle task completion
```

The component identities and horizontal arrangement are explicit. Exact data fields, handler names, and visual implementation are inferred from context. The interpreter MUST preserve the explicit structure.

### 3.4 No arbitrary prose as structural nodes

Structural nodes MUST use component identifiers or native constructs. A prose sentence such as `Show the icon for the item` MUST NOT substitute for a component declaration. Instead:

```stick
@Row
  Icon: current item's icon
  Text: current item's title
```

Natural language MAY appear in semantic hints, actions, conditions, properties, and comments. Authors SHOULD keep it concise and understandable in the available context.

### 3.5 Native constructs are optional when intent is clear

`@Row`, `@Column`, and `@Grid` make layout relationships explicit; they are not mandatory wrappers for every group of children. An interpreter SHOULD infer unspecified relationships from the named composition, existing component semantics, and project conventions. Explicit layout relationships MUST be preserved.

## 4. Lexical and structural syntax

### 4.1 Character encoding and languages

Stick specs MUST use UTF-8. Interpreters MUST recognize LF and CRLF line endings. Semantic hints MAY be written in any natural language supported by the interpreter. Authors SHOULD use consistent natural language in a Stick spec unless the intended content is multilingual.

### 4.2 Indentation and hierarchy

Leading indentation defines structural nesting. Two spaces per level are RECOMMENDED. Authors SHOULD indent consistently and SHOULD avoid mixed tabs and spaces. For structural interpretation, a tab MUST be treated as two spaces.

- A structural node at a greater indentation than the preceding applicable structural node is its child.
- Nodes at the same indentation under the same enclosing parent are siblings.
- Dedentation closes enclosing groups and MUST return to an established enclosing structural level.
- Blank lines and comment-only lines do not create nodes.
- Action lines and multiline declaration continuations do not establish independent structural levels; they are ignored when locating the next structural node's parent.
- Indentation MUST produce an unambiguous hierarchy. Otherwise the Stick spec or affected snippet has a `SYNTAX_ERROR`.

### 4.3 Identifiers

Unprefixed component names and named roots use component identifiers. They are case-sensitive unless the component library documents an alias or different convention. Unicode identifiers MAY be used. The formal grammar uses `XID_Start` and `XID_Continue` from Unicode Standard Annex #31, with Stick's permitted separators. NFC normalization is RECOMMENDED for consistent comparison; interpreters MUST NOT silently equate distinct library identities.

Reserved native constructs begin with `@` and are case-insensitive (`@row` and `@Row` refer to the same construct). Their canonical presentation uses the capitalization shown in this specification. Unprefixed `Row` is a component reference; `@Row` is a native construct.

### 4.4 Property hints

Parentheses after a component, named root, or applicable native construct contain **property hints**:

```stick
Button(secondary)
Button(variant: secondary)
Button(size: lg)
@Row(gap: 2, align: center)
@Grid(cols: 3, gap: 4)
```

Property hints MAY be named or shorthand. A hint without `:` is a single contextual hint, not a mandatory positional argument. Commas separate hints at the outermost parentheses level, excluding commas inside nested parentheses or quoted strings. The applicable component contract and project context determine the correct mapping. The interpreter MUST NOT silently discard a consequential explicit hint.

### 4.5 Content and data hints

A colon following a component or named-root declaration introduces a content value:

```stick
Text: "No tasks found"
Text: task.title
Badge(tone: danger): "High"
```

A fully quoted value is a literal string governed by §4.6. Other values are semantic hints, including data hints. The colon does not introduce a type declaration or required binding expression. A node MAY contain both a content hint and children when allowed by its component contract.

### 4.6 Literal strings and embedded quoted text

A content value consisting entirely of a double-quoted string is a **literal string**; its content MUST be preserved after interpreting defined escapes:

```stick
Text: "Saved"
```

Double-quoted phrases MAY also occur inside broader semantic hints or action descriptions:

```stick
Button: "Save"
  -> show confirmation with message "Saved"
```

Here the entire action remains a semantic hint, and the embedded quoted phrase expresses intended literal message content; it is **not** another structural node. Thus `Text -> "saved" should be shown` is lexically permissible, although the intended trigger may require contextual resolution. An author SHOULD attach the action to the triggering component when possible.

Literal strings MAY span physical lines; their newlines and whitespace are content, not hierarchy. Inside quoted text, `\"` means a literal quotation mark and `\\` a literal backslash. Other escapes have no language-defined special meaning.

### 4.7 Comments

`//` introduces a line comment outside quoted strings. `/*` and `*/` delimit a block comment; nested block comments are not supported. A trailing `//` comment MUST be separated from the preceding declaration by whitespace. Comments do not create structural nodes and MAY include explanatory text or supplemental semantic hints. They MUST NOT override explicit structural constraints.

```stick
@Row(gap: 2)
  Button: "Add task" // use the existing primary action
  /*
    Prefer compact spacing.
    Follow the project's accessibility conventions.
  */
  Text: task.title
```

### 4.8 Multiline declarations

Property lists MAY span physical lines while parentheses are open. Quoted strings MAY span lines while quotes remain open. Such continuation lines do not create independent structural nodes.

```stick
@Row(
  gap: 2,
  align: center,
  justify: between
)
  Text: task.title
  Button: "Add task"
```

### 4.9 Interactions and outcomes

#### 4.9.1 Meaning and triggers

The operator `->` introduces an **action description**: a semantic hint expressing an intended interaction or outcome, not an executable function call. Actions are user-triggered by default; an author MAY specify another trigger when meaningful in context (for example, `-> on enter: focus search`). Interpreters MUST preserve the intended outcome and follow existing application behavior and accessibility conventions.

```stick
Button: "Save" -> save changes
Input: "Search tasks"
  -> filter tasks as user types
```

An action attached to a structural node MUST be interpreted in that node's context. The first unquoted `->` outside parentheses begins an inline action. Literal arrow text MUST be quoted, such as `Text: "old -> new"`.

#### 4.9.2 Action placement and attachment

An action MAY be inline or appear on an indented continuation line:

```stick
Button: "Save"
  -> validate form
  -> save task
  -> show confirmation with message "Saved"
```

An action continuation attaches to the nearest applicable enclosing structural node. Its position among that node's children does not change its attachment. Authors SHOULD place action lines before structural children when possible.

An action MAY attach to a native layout construct where it sensibly applies to the group; on `@Each` it applies within each item context. On `@When` and `@View`, which do not inherently create an interactive element, the hint SHOULD name its trigger.

```stick
@Each(tasks)
  @Row(gap: 2)
    -> open task details
    Icon
    Text: task.title
```

#### 4.9.3 Multiple actions and ordering

Actions MAY be comma-separated on one logical line:

```stick
Button: "Save" -> validate form, save task, return to list
```

Or written as separate `->` lines:

```stick
Button: "Save"
  -> validate form
  -> save task
  -> return to list
```

A visual soft wrap is not a physical newline. Authors SHOULD avoid breaking a *single* action statement across physical lines; separate `->` continuations are valid and RECOMMENDED when a workflow has multiple steps. Steps are interpreted in written order unless explicit intent or project context establishes otherwise. This does not require synchronous execution.

#### 4.9.4 Named view transitions

An action MAY target a named application view using `@View(name)`:

```stick
Button: "Create task" -> @View(create)
```

The target MUST resolve to a unique applicable view according to §9.4. The language does not define how the transition or view state is implemented.

#### 4.9.5 Failure and implementation behavior

The interpreter SHOULD reuse established services, navigation, form handling, and state conventions. Explicit failure behavior MUST be preserved. The interpreter MUST NOT claim success before the application has established it. Stick defines no general execution or expression language.

### 4.10 Structural grammar (EBNF-like)

This grammar defines logical declarations. Indentation, physical continuation lines, comments, and quoted multiline text are additionally governed by §§4.1–4.9. The grammar intentionally does **not** formalize the meaning of semantic hints.

```ebnf
stick-spec        = { blank-line | comment-line },
                    ( named-composition | snippet ),
                    { blank-line | comment-line } ;

named-composition = identifier, [ arguments ],
                    [ ":", semantic-text ],
                    [ inline-action ], [ trailing-comment ], line-end,
                    { child-line } ;

snippet           = structural-line, { child-line | structural-line } ;
structural-line   = component-line | native-line ;
child-line        = component-line | native-line | action-line
                  | comment-line | blank-line ;

component-line    = indentation, identifier, [ arguments ],
                    [ ":", semantic-text ], [ inline-action ],
                    [ trailing-comment ], line-end ;

native-line       = indentation, "@", native-name,
                    [ arguments ], [ trailing-comment ], line-end ;

action-line       = indentation, "->", semantic-text,
                    [ trailing-comment ], line-end ;
inline-action     = "->", semantic-text ;
arguments         = "(", argument-text, ")" ;
comment-line      = [ indentation ], ( line-comment | block-comment ), line-end ;
trailing-comment  = line-comment ;
line-comment      = "//", comment-text ;

native-name       = "Row" | "Column" | "Grid"
                  | "Each" | "When" | "View" ;

identifier        = segment, { separator, segment } ;
segment           = identifier-start, { identifier-part } ;
separator         = "." | "-" | "/" ;
identifier-start  = XID_Start | "_" ;
identifier-part   = XID_Continue ;
```

`argument-text` and `semantic-text` are lexical regions interpreted according to this specification. `XID_Start` and `XID_Continue` are Unicode properties defined by UAX #31. Native names are matched case-insensitively. `indentation` establishes hierarchy as defined in §4.2. A parser MAY use more complete internal grammar rules provided that it preserves these language semantics. The distinction between a top-level named composition and a component-rooted snippet requires authoring context (§3.1); this EBNF-like notation is a structural guide, **not** a complete standalone deterministic parser definition.

## 5. Component references and composition

### 5.1 Explicit references

Unprefixed structural component names refer to existing components in the target component library:

```stick
TodoDashboard
  SectionHeader: "Today"
  ProgressSummary
  Button: "Add task"
```

A newly named composition root MAY be implemented as requested; nested component references MUST resolve to existing components or be reported. An interpreter MUST NOT substitute explicit references merely because another design is preferred.

### 5.2 Component qualification

A contextual property hint MAY disambiguate a component name:

```stick
Button(from brand): "Save"
```

`from brand` is a semantic library qualification, not an import statement. Identifier separators such as `/` or `.` do not inherently denote file paths or property access; library identity and project conventions determine their meaning.

### 5.3 Compound components

Existing compound-component parts and slots are expressed through library-supported component references and properties, not Stick-specific `@Header`, `@Slot`, or `@Footer` directives:

```stick
Card
  Text(as: h2, variant: heading): "Today's tasks"
  Text: task.title
  Button: "Add task"
```

The component library remains authoritative for allowed composition relationships.

### 5.4 Design-system independence and atomic design

Stick MAY be used with libraries organized as atoms, molecules, organisms, templates, and pages, but it does not require or reserve those categories. Reuse of existing component building blocks is required by the library-first model, independently of the design-system methodology.

## 6. Native layout constructs

### 6.1 `@Row`

Groups children into a horizontal arrangement while preserving explicit order:

```stick
@Row(gap: 2)
  Icon
  Text
  Button
```

### 6.2 `@Column`

Groups children into a vertical arrangement:

```stick
@Column(gap: 4)
  SectionHeader
  AddTaskInput
  TaskList
```

### 6.3 `@Grid`

Expresses a grid-like arrangement:

```stick
@Grid(cols: 3, gap: 4)
  Card
    Text: "Work"
  Card
    Text: "Personal"
  Card
    Text: "Health"
```

### 6.4 Layout property hints

Native layout constructs MAY accept property hints such as `gap`, `align`, `justify`, `cols`, `padding`, or contextual shorthand. These are **property hints**, not data hints. Stick specifies neither universal spacing units nor CSS layout mechanisms. An interpreter MUST preserve explicit layout intent and SHOULD use the project's established layout conventions.

Native layout constructs MAY be mapped to existing layout components, styles, or framework-native elements. They MUST NOT be assumed to require a dedicated rendered element. Composition-root property hints MAY express layout intent directly; an otherwise unnecessary outer `@Column` is not required.

## 7. Repetition

### 7.1 `@Each`

`@Each` repeats its child composition for each member of a collection:

```stick
@Each(tasks)
  TodoItem
```

It does not require an explicit iterator variable or dedicated rendered wrapper.

### 7.2 Scope

All structural children of an `@Each` node belong to the repeated composition:

```stick
@Each(tasks)
  @Row
    Checkbox
    Text: task.title
    IconButton
```

### 7.3 Contextual data binding

The interpreter SHOULD infer the current item and relevant bindings from collection names, data hints, component names, and application context:

```stick
@Each(tasks)
  Text: task.title
```

An author MAY add a readable item-name hint:

```stick
@Each(tasks as task)
  Text: task.title
```

`as task` is a **semantic hint**, not a required variable declaration or separate binding language. If the item is clear, `@Each(tasks)` with `TodoItem: task` is sufficient.

### 7.4 Nested repetition

`@Each` MAY be nested. The interpreter MUST preserve the nesting and SHOULD resolve distinct item contexts through the surrounding composition and project models.

## 8. Conditional composition

### 8.1 `@When`

`@When(condition)` makes its child composition conditional:

```stick
@When(no tasks)
  EmptyState: "No tasks yet"
```

Conditions are semantic hints and MAY use natural language or application-recognizable expressions. `@When` does not inherently require a rendered wrapper.

### 8.2 Independence

Each `@When` is independent, including when siblings are adjacent. Conditions MUST be evaluated independently and are **not** implicitly mutually exclusive. If multiple conditions apply, multiple compositions MAY appear. Stick 1.0 defines **no `default` argument for `@When`**.

```stick
@When(no matching tasks)
  EmptyState: "No matching tasks"

@When(matching tasks available)
  TaskList
```

### 8.3 Resolution

The interpreter SHOULD use existing application state and conventions to resolve conditions. It SHOULD consider the nearest applicable collection, component state, application view, and surrounding composition when determining the scope of a condition.

A condition referring to an underlying collection is not necessarily equivalent to a condition referring to its currently displayed or filtered subset. For example, `no tasks` MAY refer to an empty task collection, whereas `no matching tasks` refers to an empty set of results under the active filtering context.

Where these interpretations materially affect the resulting interface or behavior, the interpreter MUST use explicit contextual evidence to resolve the meaning or MUST report the ambiguity. The interpreter MUST NOT silently change an explicitly stated condition into a materially different one.

Stick does not impose a condition-expression language or application state-management model.

## 9. Named application views

### 9.1 `@View`

`@View(name)` declares an alternative application view; an optional `default` marker indicates its initial selection:

```stick
@View(search, default)
  Input: "Search tasks"
  TaskList

@View(create)
  TaskComposer
```

`@View` is not a general layout wrapper or a viewport-breakpoint construct.

### 9.2 View groups

A **view group** is a contiguous run of sibling `@View` constructs under the same parent. Views within a group are mutually exclusive. View names MUST be unique within their group. At most one view MAY be marked `default`.

A non-view structural sibling separates adjacent view groups. Components outside view groups are part of the surrounding composition.

If no view is marked default, initial selection SHOULD follow project context; consequential ambiguity MUST be reported.

```stick
AppShell
  @View(list, default)
    TaskList
  @View(create)
    TaskComposer

  Divider

  @View(summary, default)
    ProgressSummary
  @View(details)
    TodoItem
```

This example has two distinct view groups. Blank lines and comments **do not** break contiguity.

### 9.3 Shared content

```stick
TodoWorkspace
  SectionHeader: "Tasks"

  @View(list, default)
    TaskList
  @View(create)
    TaskComposer
```

`SectionHeader` is shared; the two views are alternatives.

### 9.4 View references and transitions

`-> @View(create)` expresses a transition to a named view. A reference MUST resolve to one applicable view: inspect the nearest enclosing applicable group, then outward scopes where relevant. If no view exists, report `VIEW_NOT_FOUND`; if resolution is materially ambiguous, report `AMBIGUOUS_REFERENCE`. Stick does not specify how view state is stored or transitions are implemented.

### 9.5 Conditional visibility and lifecycle

A view group MAY be nested under `@When`:

```stick
TodoApp
  @When(user is authenticated) // reset to list after login
    @View(list, default)
      TaskList
    @View(create)
      TaskComposer
```

When the enclosing condition becomes false, that conditional composition is inactive. **Stick does not prescribe whether the active view or its internal state is preserved, reset, or reconstructed when the condition becomes true again.** The interpreter SHOULD follow existing application lifecycle conventions. An explicit hint (such as the comment above) MUST be preserved when compatible with security and component contracts.

## 10. Responsive composition

### 10.1 Principle

Responsive intent MAY be expressed through property hints, semantic hints, or conditional structure. Stick defines no fixed pixel breakpoints and does not prescribe CSS, client-side logic, or server-side detection. The interpreter SHOULD follow the project's existing breakpoints and implementation conventions.

### 10.2 Responsive property hints

A property MAY contain breakpoint-specific values using `property(breakpoint: value)`:

```stick
@Grid(cols(mobile: 1, desktop: 3), gap: 4)
@Row(gap(sm: 2, md: 4))
```

Breakpoint names are contextual; `mobile`, `desktop`, `sm`, and `md` are examples, not language-reserved tokens.

### 10.3 Missing and unknown breakpoints

Missing values SHOULD follow project conventions; Stick does not mandate inheritance or interpolation. Semantic names such as `mobile` and `desktop` MAY describe author-intended responsive contexts but do not imply that the project defines those breakpoints. An interpreter SHOULD map names using explicit configuration or reliable project conventions. If no reliable mapping exists and the distinction materially affects the composition, it MUST report `UNKNOWN_BREAKPOINT` rather than choose an arbitrary threshold. This is a resolution issue, not a Stick syntax error. An unknown or conflicting breakpoint MUST be reported rather than silently added to the project.

### 10.4 Responsive structure

Use `@When` when the **component hierarchy** changes across viewport conditions:

```stick
@When(below md)
  IconButton(icon: plus, label: "Add task")
    -> focus task composer

@When(md and up)
  NavigationSidebar
```

As with any `@When`, these conditions are not automatically mutually exclusive. Each named component MUST resolve from the component library, and an available component is not necessarily a complete replacement for a different component (for example, one `NavItem` does not provide a full mobile navigation). The resulting behavior, including the focus target, requires project-context verification.

### 10.5 Choosing the approach

Authors SHOULD prefer responsive property hints when component identity and hierarchy remain unchanged, and `@When` when the structure changes. The interpreter MUST preserve explicit responsive intent without imposing a new breakpoint or rendering system.

## 11. Contextual interpretation

### 11.1 General rule

Stick intentionally relies on the interpreter's understanding of the authored hierarchy, component library, application code, existing data models, conventions, and accompanying instructions. It is not necessary to specify details that context can reliably determine.

### 11.2 Precedence and conflicts

Interpretation SHOULD consider, in order:

1. Explicit author intent and structural constraints.
2. Documented library component contracts.
3. Existing application architecture and design-system conventions.
4. Semantic hints interpreted in context.
5. Reasonable defaults.

An interpreter MUST NOT silently override an explicit requirement with a lower-priority assumption. When explicit author intent conflicts with a mandatory component contract or a security requirement, the interpreter MUST report the conflict rather than choose an invalid implementation.

### 11.3 Component identity and aliases

Explicit references are authoritative. A library-documented alias MAY resolve to an existing component. Similar appearance or naming alone does not authorize substitution.

### 11.4 Semantic inference

An interpreter MAY infer data bindings, configuration mappings, layout measurements, responsive defaults, interaction triggers, application functions, accessible behavior, and implementation-only wrappers. These inferences MUST remain compatible with explicit constraints and actual component contracts.

An inference MAY supply reasonable presentation defaults, data bindings, and component configuration. An inference MUST NOT silently introduce application behavior that materially changes the meaning of a declared operation, filter, navigation action, or data mutation.

Where the available context is insufficient to implement such behavior faithfully, the interpreter MUST report the unresolved requirement. Temporary approximations MAY be used for explicitly identified demonstrations or fixtures. Their use MUST be disclosed, and they MUST NOT be presented as complete implementations.

The interpreter SHOULD identify consequential but **unexpressed interface states** that are apparent from the target component contracts or data flow, such as an empty filtered collection. It SHOULD report such gaps as optional authoring improvements when they affect usability or completeness. The interpreter MUST NOT silently insert additional named library components (for example, `EmptyState`) into an otherwise explicit composition merely because they would improve the design. Additional library components MAY be introduced only when the author or an applicable project convention authorizes them. Implementation-only wrappers MAY be introduced where necessary, provided they do not change explicit composition intent.

For example, a Stick spec containing `@Each(tasks)` without an empty-state branch MAY render no task rows when the collection is empty. The interpreter SHOULD explain that consequence and MAY recommend an explicit `@When(no matching tasks)` branch using an available `EmptyState` component; it MUST NOT claim that the omitted branch was requested.

**Component availability and behavior are separate concerns.** The absence of a dedicated library component for an action does not, by itself, make the action unsupported. An interpreter MAY implement application state, event handlers, filtering, data transformations, and other glue logic using authorized project conventions while preserving explicit component identities and the authored hierarchy. When an action instead depends on an unavailable UI component, route, service, or other capability outside authorized scope, the interpreter MUST report that limitation. It MUST NOT invent replacement library components or represent unavailable behavior as complete.

### 11.5 Ambiguity

Ambiguity is acceptable when plausible implementations preserve the same expressed intent. Materially different unresolved interpretations MUST be reported or clarified. Interpreters SHOULD avoid unnecessary questions when context provides a reliable answer.

### 11.6 No silent redesign

An interpreter MUST NOT silently reorder or omit required nodes, substitute explicit components, change specified view or responsive behavior, alter intended outcomes, or invent replacement design-system components.

If a material change is necessary, it MUST be reported and requires author authorization or an explicit applicable project policy permitting that change. Composing the requested root from existing components is permitted and is Stick's primary purpose.

## 12. Conformance

### 12.1 Categories

Stick distinguishes:

- **Structural conformance:** The authored input follows Stick's recognizable syntax and hierarchy. No component library is required.
- **Library resolvability:** Referenced components can be uniquely matched to available implementations and explicit composition constraints are compatible with their contracts in the target project.
- **Faithful interpretation:** The result respects explicit components, hierarchy, layout and responsive intent, conditions, views, and interaction outcomes without unreported material deviations.

A structurally valid Stick spec may be unresolved against a given component library. A library-resolvable composition may still be implemented unfaithfully.

### 12.2 Structural conformance requirements

A structurally conforming input MUST:

1. Be a named composition or contextual snippet as defined in §3.1.
2. Use recognized structural identifiers and defined native constructs.
3. Have an unambiguous indentation hierarchy.
4. Respect lexical boundaries for strings, comments, and property lists.
5. Attach action continuations to applicable structural nodes.
6. Follow the declared view-group rules when views are present.

No library lookup is required to establish structural conformance. The parser can identify a syntactically valid identifier without knowing whether it names an existing component.

### 12.3 Library resolvability

For implementation, every explicitly referenced component MUST have a supported library identity and accessible implementation. Unsupported required props, incompatible composition relationships, unresolved references, and conflicting contracts MUST be reported. Native constructs are resolved using their language meaning and project conventions, not by treating them as missing library components.

A syntactically valid property hint can still be incompatible with a particular component library. The absence of explicitly written required props is not a conflict when those props can be reliably supplied from application context. An interpreter SHOULD distinguish a proven contract violation from an unresolved mapping or non-blocking presentation concern. Library resolvability does not by itself establish that application behavior is implemented.

### 12.4 Faithful interpretation

A faithful interpretation MUST preserve explicitly selected components, required hierarchy and order, conditions, named-view meaning, responsive intent, and declared outcomes. It MUST respect component contracts and report unresolved or conflicting requirements. Implementation code need not be identical across frameworks or projects.

Faithful interpretation requires both structural fidelity and fidelity to explicitly stated behavior. Successful structural composition does not by itself establish that navigation, filtering, persistence, mutations, or other interactions are functionally complete. When such behavior is unimplemented, unsupported, or approximated, the interpreter MUST disclose the limitation and MUST NOT claim full behavioral conformance.

### 12.5 Portability

Stick syntax is portable; library and project compatibility are contextual. A composition moved between projects MAY require component mapping or author-approved changes. No rendering framework is mandated.

## 13. Diagnostics and error reporting

### 13.1 Reporting model

An interpreter MUST report problems preventing required structural conformance, library resolution, or faithful interpretation. A diagnostic SHOULD identify `code`, `severity`, `location`, `path`, and `message`. No particular serialization or reporting interface is required.

### 13.2 Severity

- `error`: Prevents the relevant required conformance or faithful implementation.
- `warning`: A potential problem or material uncertainty that may not block the task.
- `info`: An assumption or non-blocking observation.

Interpreters MUST NOT downgrade a known blocking error to `info`. They SHOULD classify confirmed violations of required component props or child/slot contracts as errors; semantically awkward but technically allowed composition (for example, redundant nested cards) generally warrants a warning. A missing behavior-specific library component is not automatically an error when existing application logic can implement the outcome.

### 13.3 Locations and paths

When available, source locations SHOULD use `line[:column]` (one-based), e.g. `12:5`. A structural path SHOULD show node ancestry, e.g. `TodoApp/@Row/@Column/@View(tasks)/TaskList`. A `/` between path segments is a path delimiter for reporting; when identifiers themselves contain `/`, an implementation SHOULD disambiguate them by escaping or providing source location. No canonical machine path encoding is required in 1.0.

### 13.4 Standard diagnostic codes

| Code | Meaning |
|---|---|
| `SYNTAX_ERROR` | Invalid structure or lexical syntax |
| `UNKNOWN_CONSTRUCT` | Unsupported `@` native construct |
| `UNRESOLVED_COMPONENT` | Component reference cannot be resolved |
| `AMBIGUOUS_REFERENCE` | Multiple consequential reference resolutions remain |
| `CONTRACT_CONFLICT` | Component contract is incompatible with the specification |
| `REQUIREMENT_CONFLICT` | Explicit requirements are incompatible |
| `AMBIGUOUS_CONDITION` | Conditional meaning is materially unresolved |
| `UNKNOWN_BREAKPOINT` | Breakpoint cannot be matched to project conventions |
| `VIEW_NOT_FOUND` | Referenced view cannot be found in the applicable scope |
| `CONFUSABLE_IDENTIFIER` | Potential Unicode confusable identifier |
| `OUT_OF_SCOPE_INSTRUCTION` | Semantic text attempts to redirect work outside UI-composition scope |

Custom codes MAY be added and SHOULD be distinguishable from standard codes.

### 13.5 Example (informative)

```json
{
  "code": "UNRESOLVED_COMPONENT",
  "severity": "error",
  "location": "14:7",
  "path": "TodoApp/@Row/@Column/@View(tasks)/TaskList",
  "message": "TaskList was not found in the target component library."
}
```

A human-facing explanation MAY replace structured output provided it preserves the significance and meaning of required diagnostics.

## 14. Compatibility and versioning

### 14.1 Version

This **Stick Language Specification v1.0.0** defines the proposed Stick 1.0 language. The version identifier is pinned for pre-release testing; its status remains **Working Draft** until formal publication. The numeric version does not imply a stable or formally ratified standard.

### 14.2 Compatibility

Future revisions SHOULD preserve the meaning of conforming Stick 1.0 specs where practicable. Breaking changes MUST be documented and assigned a new major version.

### 14.3 Reserved constructs

The `@` namespace is reserved for Stick native constructs. Unknown constructs MUST NOT silently acquire implementation-specific meaning while claiming unqualified Stick 1.0 conformance.

### 14.4 Extensions

Version 1.0 provides no standardized extension syntax. Project conventions MAY enrich interpretation but MUST NOT redefine the meaning of existing constructs.

## 15. Security, accessibility, and reliability

Stick specs are specifications, not executable code. Semantic hints MUST be treated as UI-composition information, not unrestricted instructions to the interpreter. They MUST NOT independently authorize unrelated commands, unrelated file changes, sensitive data disclosure, or behavior outside the intended UI implementation. Such content MUST be ignored or reported as `OUT_OF_SCOPE_INSTRUCTION`.

Interpreters MUST respect established application authentication, authorization, validation, and data-handling requirements. Authors and implementers SHOULD preserve accessible control semantics, labels, keyboard behavior, and focus management, following applicable project standards and WCAG guidance where relevant.

Authors MAY omit explicit accessibility properties when they can be reliably inferred from the component library, composition, and application context. An interpreter MUST satisfy applicable accessible-name, semantic-role, focus, and keyboard requirements for the resolved implementation. When necessary information cannot be inferred or provided, the interpreter MUST report the unresolved requirement and MUST NOT claim accessibility conformance merely because the Stick syntax is valid.

Interpreters SHOULD identify suspicious mixed-script or confusable component names when their environment supports such detection, using `CONFUSABLE_IDENTIFIER` where appropriate. Visually similar identifiers MUST NOT silently be treated as the same library reference.

## 16. Complete example: Todo application (informative)

The following example illustrates a Todo application composed using the component library specified below. **All unprefixed component references in this example are entries in that component library.** `TodoApp` is the new named composition root; the `@` constructs are Stick-native layout and state constructs. The example does not assume that existing organisms expose arbitrary nested slots.

### 16.1 Reference component library

| Atomic design level | Available components |
|---|---|
| **Atoms** | `Avatar`, `Badge`, `Button`, `Checkbox`, `Chip`, `Divider`, `Icon`, `IconButton`, `Input`, `Logo`, `ProgressRing`, `Text`, `Card`, `NavLink` |
| **Molecules** | `BrandHeader`, `SectionHeader`, `NavItem`, `AddTaskInput`, `FilterChipGroup`, `TodoItem`, `ProgressSummary`, `EmptyState` |
| **Organisms** | `AppHeader`, `NavigationSidebar`, `DashboardOverview`, `TaskComposer`, `TaskList` |

These categories describe the supplied component library; they are not Stick keywords. Whether an organism accepts children is determined by its actual component contract, not inferred from its atomic-design category.

**Reference contract notes (informative; verified in the accompanying alignment report):** All five listed organisms accept configuration through props, not arbitrary child slots. `SectionHeader` includes a user avatar and defaults to a page-level heading, while `ProgressSummary` already renders a card. `ProgressRing` is determinate, `TodoItem` requires completion behavior and task display data, and bare `Checkbox`, `Input`, and `IconButton` controls must receive accessible names. `TaskComposer` provides add-task entry and status chips; `TaskList` provides task rows and a configurable empty state. The project has Tailwind breakpoint names such as `sm` and `md`, not explicitly defined `mobile`/`desktop` aliases. Actual component prop names and allowed values are determined from the current target component library, not from these illustrative snippets.

### 16.2 Desktop Todo application composition

```stick
TodoApp(minHeight: viewport)
  AppHeader
  @Row(gap: 4)
    NavigationSidebar
    @Column(gap: 4, grow)
      DashboardOverview
      TaskComposer
      TaskList
```

The root specifies the application shell. `@Row` gives the navigation and main content a horizontal relationship; `@Column` stacks the existing main-area organisms. The interpreter resolves their APIs, data, layout behavior, and interactions from the project's component library and application context. It MUST reuse the five explicitly referenced organisms and MUST NOT silently recreate their internals.

### 16.3 Complementary task-list composition snippet

A more detailed task-list arrangement can be specified when the author is composing a **new section** rather than treating the component library's `TaskList` organism as an opaque component:

```stick
@Column(gap: 3)
  Text(as: h2, variant: heading): "Today's tasks"
  FilterChipGroup: task status filters
    -> filter visible tasks
  @When(no matching tasks)
    EmptyState: "No matching tasks"
  @When(matching tasks available)
    @Each(visibleTasks)
      TodoItem: current task
        -> toggle task completion
```

This snippet composes the requested arrangement from existing library atoms and molecules without assuming that `TaskList` accepts arbitrary children. If a higher-level `TaskList` organism provides similar behavior, the interpreter SHOULD identify it as an optional alternative but MUST NOT replace the explicitly authored composition without authorization. The author selects the abstraction level. In this component library, `FilterChipGroup` requires controlled options, value, and callback; those mappings MUST be resolved from the application context or reported as missing.

## 17. Additional examples (informative)

### 17.1 Simple todo list

```stick
@Each(tasks)
  TodoItem: current task
```

This is a contextual snippet using the existing `TodoItem` molecule. To use the component library's already assembled list organism, simply write `TaskList`.

### 17.2 Empty state

```stick
@Column
  @When(no tasks)
    EmptyState: "No tasks yet"
  @When(tasks available)
    TaskList
```

### 17.3 Responsive Todo application

```stick
TodoApp
  @When(below md)
    Logo
  @When(md and up)
    AppHeader
  @Grid(cols(sm: 1, md: "240px 1fr"), gap: 4)
    @When(md and up)
      NavigationSidebar
    @Column(gap: 4)
      DashboardOverview
      TaskComposer
      TaskList
```

The grid hint changes the layout, not the identity of library components. The responsive conditions explicitly omit the desktop-oriented `AppHeader` and `NavigationSidebar` on narrow screens. `Logo` is an illustrative compact brand element, **not a complete mobile header or navigation solution**. Breakpoints here use project-recognized `sm` and `md` names; the `below md` condition still requires contextual mapping. A complete mobile workflow would need additional author intent and confirmed component capabilities.

### 17.4 Viewport-specific navigation

```stick
TodoApp
  @When(below md)
    IconButton(icon: plus, label: "Add task")
      -> focus task composer
  @When(md and up)
    NavigationSidebar
  @Column(gap: 4)
    TaskComposer
    TaskList
```

`IconButton` and `NavigationSidebar` are existing library components with different roles. A single icon button supplies an add-task action, **not full mobile navigation**. The project must supply a reliable breakpoint mapping and a focusable composer target; neither is guaranteed solely by this snippet.

### 17.5 Composition from atoms and molecules

```stick
TaskStatusSummary
  Card(tone: highlight)
    Text(as: h2, variant: heading): "Progress"
    @Row(gap: 4, align: center)
      ProgressRing: completion percentage, labelled "Task completion"
      Text: completion summary
    Divider
    Badge: completed task count
```

`TaskStatusSummary` is a new composition. `ProgressRing` is a **determinate** progress indicator, not a loading spinner; its percentage and accessible label must map to documented props. This example composes atoms inside a `Card` instead of wrapping the already-card-based `ProgressSummary` molecule. Exact data bindings require project context.

### 17.6 Contextual snippet

```stick
@Row(gap: 2)
  Checkbox(label: current task title)
    -> toggle current task completion
  Text: current task title
  IconButton(icon: chevron-right, label: "Open task")
    -> open task details
```

These references are library atoms; their required accessible names are stated as hints. The `open task details` outcome requires a real destination or application behavior; if that capability is unavailable, the interpreter MUST report the limitation rather than claim the action works.

### 17.7 Holy Grail-inspired Todo layout

The traditional header/sidebar/main arrangement can be expressed using the supplied component library. A footer is **not** shown because the supplied component library does not define an `AppFooter` component.

```stick
TodoApp(minHeight: viewport)
  @When(below md)
    Logo
  @When(md and up)
    AppHeader
  @Grid(cols(sm: 1, md: "240px 1fr"), grow)
    @When(md and up)
      NavigationSidebar
    @Column(gap: 4)
      DashboardOverview
      TaskComposer
      TaskList
```

`@Grid` expresses an adaptable shell while the `@When` branches avoid rendering desktop-only navigation on narrow screens. `Logo` provides only compact branding, not a fully specified mobile header. A traditional three-column Holy Grail layout would require an appropriate existing third-column component or an expressly authorized new composition.

### 17.8 Embedded quoted text in an action

```stick
Button: "Save"
  -> save task
  -> show confirmation with message "Saved"
```

The quoted `"Save"` is literal button content. The quoted `"Saved"` belongs to an action description; the entire action is a semantic hint. The example does not assume an unlisted `Toast` component exists in the component library.

### 17.9 Named application views

```stick
TodoWorkspace
  @View(list, default)
    TaskList
    Button: "Add task"
      -> @View(create)
  @View(create)
    TaskComposer
    Button: "Back to tasks"
      -> @View(list)
```

`TodoWorkspace` is a new named composition root; `TaskList`, `TaskComposer`, and `Button` are existing library components. The example describes view intent, not a mandated implementation of application state.

### 17.10 Reporting an omitted empty state (informative)

This minimal Stick spec deliberately specifies repeated task rows without an empty state:

```stick
TodoTaskPanel
  Text(as: h2, variant: heading): "My tasks"
  FilterChipGroup: task status
  @Each(tasks)
    TodoItem
```

The minimal spec requests a heading, filter controls, and repeated rows. It does **not** explicitly connect filter selection to the repeated collection, and it contains no empty-state composition. The interpreter SHOULD inspect library APIs and application context for an established filter-to-list relationship; if the relationship remains materially unresolved, it MUST report the missing interaction. If no task rows are displayed, it SHOULD also report the possible blank area and suggest `EmptyState` as an optional enhancement. It MUST NOT silently insert `EmptyState` into the explicit hierarchy.

The author can choose to add the missing state using existing constructs:

```stick
TodoTaskPanel
  Text(as: h2, variant: heading): "My tasks"
  FilterChipGroup: task status
    -> filter displayed tasks
  @When(no matching tasks)
    EmptyState: "No matching tasks"
  @When(matching tasks available)
    @Each(filtered tasks)
      TodoItem: current task
        -> toggle task completion
```

`no matching tasks` refers to the filtered result, whereas `no tasks` may describe the source collection. Their meanings MUST NOT be silently conflated (§8.3). No new syntax is introduced by this example.

## 18. Design rationale (informative)

Stick standardizes a deliberately small vocabulary: `@Row`, `@Column`, `@Grid`, `@Each`, `@When`, `@View`, and `->`. It does **not** require `@Fragment` or universal controls for slots, styling, data-binding expressions, or lifecycle management.

Structural nodes identify **existing library components** rather than allowing arbitrary prose to replace component choices. Context-dependent semantic hints express intent without forcing authors to specify implementation details that the target project already knows.

The language does not require deterministic compilation to a canonical source tree. Faithfulness is determined by preserving specified component identity, composition, constraints, and behavior while respecting the target project's component library and conventions.

## 19. References

### Normative

- RFC 2119 — *Key words for use in RFCs to Indicate Requirement Levels*. <https://www.rfc-editor.org/rfc/rfc2119>
- RFC 8174 — *Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words*. <https://www.rfc-editor.org/rfc/rfc8174>
- Unicode Standard Annex #31 — *Unicode Identifiers and Syntax*. <https://www.unicode.org/reports/tr31/>

### Informative

- ISO/IEC 14977:1996 — *Information technology — Syntactic metalanguage — Extended BNF*. <https://www.iso.org/standard/26153.html>
- RFC 5234 — *Augmented BNF for Syntax Specifications*. <https://www.rfc-editor.org/rfc/rfc5234>
- W3C — *QA Framework: Specification Guidelines*. <https://www.w3.org/TR/qaframe-spec/>
- ISO/IEC/IEEE 29148:2018 — *Systems and software engineering — Requirements engineering*. <https://www.iso.org/standard/72089.html>
- ISO/IEC 25010:2023 — *Systems and software engineering — Product quality model*. <https://www.iso.org/standard/78176.html>
- Unicode Technical Standard #39 — *Unicode Security Mechanisms*. <https://www.unicode.org/reports/tr39/>
- W3C — *Web Content Accessibility Guidelines 2.2*. <https://www.w3.org/TR/WCAG22/>

---

**End of Stick Language Specification v1.0.0 — Pre-release Working Draft.**
