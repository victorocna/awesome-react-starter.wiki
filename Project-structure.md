Welcome to this project's structure overview. Keep in mind project structure is highly subjective.

Having a single and simple project structure that every team member adheres to is a **huge advantage**.

The goal of this project structure is to keep important files easily discoverable.

## Folders

- `api` - includes every API query to create/update/delete data
- `auth` - includes the authentication logic
- `components` - includes every React component and has sub-folders that split components into topics
- `constants` - includes project specific constants
- `css` - includes every CSS custom file
- `data` - includes project specific data
- `functions` - includes project specific functions
- `hooks` - includes every custom React hook
- `lib` - includes external libraries and common settings for these libraries
- `models` - includes every form model in the project
- `pages` - includes every page in the project
- `public` - includes public resources (images)

## Common components

Each project has common components and functionalities that can be used to implement custom business logic.

Common components can be found in these folders:

- `auth` - includes the authentication logic
- `components` - includes common React components
- `css` - includes common CSS files
- `hooks` - includes common React hooks
- `lib` - includes external libraries


## Custom components

Custom components are where each business adds its own business logic.

Custom components that implement the business logic must be created in these folders:

- `api` - custom API queries
- `components` - custom React components, usually grouped in sub-folders
- `constants` - custom constants
- `css` - custom CSS files
- `data` - custom data
- `functions` - custom functions
- `models` - custom form models
- `pages` - custom pages, usually grouped in sub-folders
- `public` - custom public resources (images)
