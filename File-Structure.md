The project's is structured in the following way:
```
src/
├── app/
│   ├── App.scss
│   ├── App.test.tsx
│   └── App.tsx
├── hooks/
│   ├── index.tsx
│   └── ExampleHook/
│       └── ExampleHook.tsx
├── components/
│   ├── index.tsx
│   └── ExampleComponent/
│       ├── ExampleComponent.scss
│       ├── ExampleComponent.test.scss
│       └── ExampleComponent.tsx
├── index.scss
├── index.tsx
├── assets/
└── views/
    ├── index.tsx
    └── ExampleView/
        ├── ExampleView.scss
        ├── ExampleView.test.scss
        └── ExampleView.tsx

```
## The `assets/` Directory
This directory contains assets like images, fonts, pdfs, and any other files contained in the site

## The `app/` Directory
The `app/` directory contains the following files:
```
app/
├── App.scss
├── App.test.tsx
└── App.tsx
```
`App.tsx` Contains the rendering function for base component, `<App/>`. All
react components that the user interacts with should be contained within the
`<App\>` element.

`App.scss` contains styling for the `<App/>` component, and `App.test.tsx`
contains unit tests for the component.

## The `components/` Directory
The `components/` directory contains a file `index.tsx`, as well subdirectories
for each element that appears on the various pages for the website. For
example, the website contains a navigation bar, so there is a `NavBar`
component subdirectory

The `index.tsx` file exports all the components in the subdirectories to make
imports easier later on. For example, since we have a  `NavBar` component, we
should have the following line in our `index.tsx` file:
```tsx
export { NavBar } from './NavBar/NavBar';
```
The reason why this makes life easier is discussed in [Imports and Exports](https://github.com/ud-cs-social-good/ud-cs-social-good.github.io/wiki/Imports-and-Exports)

Each component subdirectory should contain the following files:
```
ExampleComponent/
├── ExampleComponent.scss
├── ExampleComponent.test.scss
└── ExampleComponent.tsx
```
These files mean the same thing they did in the `app/` directory, i.e.
`ExampleComponent.tsx` contains the class or rendering function for
`<ExampleComponent/>`, `ExampleComponent.scss` contains styling for the
component, and `ExampleComponent.test.scss` contains testing for the component.

## The `views/` Directory
This directory is the exactly the same as the `components/` directory except it
only contains components that function as separate pages. For example, since
our website has a home page, there will be a subdirectory in `views/` for the
`HomePage` component.

Since react builds single page applications, when a user clicks on a link to go
to another page in the website, we don't actually load a new webpage, but
instead change which view component is visible to the user.

## The `hooks/` Directory
The `hooks/` directory is structured the same as the `components/` and
`views/` directories, but instead contains code for stateful services
that don't belong to a specific component.
