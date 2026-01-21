## Structure of the Monorepo

This monorepo is managed using Turborepo, a high-performance build system, and Changesets for versioning and publishing.

The monorepo contains the following packages:

- packages/react-components: This package is a collection of React components that follow the University of Guelph Brand Guidelines
- packages/web-components: This package is a collection of framework agnostic native web components that follow the University of Guelph Brand Guidelines. These components are developed using Svelte.
- packages/tailwind-theme: This package provides a common tailwind v4 config file, it is used internally in both the web-components and react-components packages but is also accessible as its own npm package.
- packages/storybook: This directory contains the code for our Storybook documentation. It acts as the documentation for all the other packages in the repo.

For more detailed explanation of each package, read their corresponding wiki pages.
