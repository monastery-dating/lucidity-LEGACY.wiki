# List of modules in monorepo

## lucy-app

This is the Lucidity application.

## lucy-editor

This is a React component for rich editing (like draft.js, Medium). It is used in Lucidity app for literate programming and can also be used as a standalone React component.

The main difference with other editors is that this one is meant to play nicely with Cerebral.js and (offline) collaborative editing.

Once the tool is stable, we will also add LateX support through MathJax as we need good math editing for Lucidity.

## lucy-compiler

This part takes a Project definition and produces a Program ready to be executed.