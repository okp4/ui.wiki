## 👀 Visualization Tool

🚀 So, now that you have created your amazing component, you need to explain how to use it and expose all the information related to this component.

Our OKP4 design system uses a tool called [Storybook](https://storybook.js.org/) which allows us to expose all our components through a catalog. 📖

You can have a look [here](https://ui.okp4.space/) to see what it looks like.

This catalog has the advantage of offering the developer the possibility to take in hand and play with each component through its properties.

As the name suggests, each component is accompanied by a story file where you can import your component and present it through several variations and contexts.

It is important to keep this in mind in order to build the most complete stories for developers.

## 🌍 Story Location

Well, you need to create a folder with the name of your component: e.g. `myComponent` in the `stories` folder.

`myComponent` will contain at least its story `MyComponent.stories.mdx`, and may also contain a stylesheet, an i18n folder for translations...

## ☀️ 🌚 Theme Switcher

The theme switcher must be used for any themed component.
It must be positioned above each story in order not to believe that it is part of the component (it is only present to simulate the change of theme for the component).

```
<ThemeProvider>
  <div style={{ padding: '20px 30px' }}>
    <ThemeSwitcher />
  </div>
  <Story />
</ThemeProvider>
```

Examples: 

![light](https://user-images.githubusercontent.com/35332974/183033143-5ff4d6cf-ce7b-4cfc-8235-9866b8465062.png)
![dark](https://user-images.githubusercontent.com/35332974/183033139-4691b486-afdb-4e58-af56-05741abb8e47.png)


## 🇫🇷 🇬🇧 Internationalization

If the component you have created is internationalized and comes with its translation files, then it is important to expose its translation keys in order to facilitate the developer's work.

For example: 

```
##### **`myComponent_en.json`**

{
  "greetings": "Hello fellow data space invader! "
}
```

We should also remember to add a link to the internationalization guide:

```
See <a href="?path=/docs/guidelines-internationalization--page">internationalization</a>
for information on how to load translations.
```

## 🎮 Properties Controls

The component you want to expose contains properties.

It is important that the developer can modify and play with these properties in order to see the component evolve according to the values passed to these props.

Basically, controls are allowed for each property, but you can also disable them if it doesn't make sense.

Indeed, we disable them when it is a property that can receive a JSX element for example, or for a function... 

The developer will find it easier to modify `isOpened` which is a Boolean property or select a size rather than creating a JSX element and passing it to the property only to test the component.

Here is how to disable a control:

```
<Story
  name="Overview"
  argTypes={{
    lastElement: {
      control: false,
      table: {
        type: { summary: 'JSX.Element' }
      }
    }
  }}
>
  {args => <Footer lastElement={renderBrandLink()} />}
</Story>

```


## 📃 Story Template

Each story must follow a certain formalism in order to have all our stories standardized.
In order of reading, you will find:

- Imports
- Meta tag with its title, affiliated component, parameters, decorators ...
- Component Name
- A very short description of this component
- A stable/unstable badge 
- A complete description
- Overview of the component with an affiliated story
- Properties with the affiliated ArgsTable
- Each property must be detailed (description, default value if any, each property value detailed by a story in a canvas)
- Responsiveness (optional)
- Internationalization (optional - if the component comes with translations files )
- Prerequisites (optional)
- Notes (optional: e.g. evolutions to come...)

## ✏️ Story Example
```mdx
import { ArgsTable, Meta, Story, Canvas } from '@storybook/addon-docs'
import { LanguageSwitcher } from 'ui/atoms/languageSwitcher/LanguageSwitcher'
import { ThemeProvider } from 'ui/atoms/theme/ThemeProvider'
import { ThemeSwitcher } from 'ui/atoms/theme/ThemeSwitcher'

<Meta
  title="Atoms/LanguageSwitcher"
  component={LanguageSwitcher}
  decorators={[
    Story => (
      <ThemeProvider>
        <div className="component-story-main language-switcher">
          <ThemeSwitcher />
          <Story />
        </div>
      </ThemeProvider>
    )
  ]}
/>

# Language Switcher

> Allows the user to change the application language.

[![stability-unstable](https://img.shields.io/badge/stability-unstable-yellow.svg)](https://github.com/emersion/stability-badges#unstable)

## Description

`LanguageSwitcher` is used to offer multi-language support to users in order to improve their experience on the application.  
Its background color is transparent in order to offer an easy implementation.

## Overview

<Story
  name="Overview"
  args={{
    languages: [
      { name: 'English', lng: 'en' },
      { name: 'Français', lng: 'fr' }
    ]
  }}
>
  {args => (
    <div style={{ display: 'flex', justifyContent: 'center' }}>
      <LanguageSwitcher {...args} />
    </div>
  )}
</Story>

## Properties

<ArgsTable story="Overview" />

## Languages

The `LanguageSwitcher` comes with a `languages` mandatory property.  
This property must respect the `Languages` format which is an array of `Language`:

type Language = {
  readonly name: string
  readonly lng: string
}

##### **`example.tsx`**

import { Languages } from '@okp4/ui'

export const MyExampleComponent: React.FC = () => {
  const allLanguages: Languages = [
    {
      "name": "English",
      "lng": "en"
    },
    {
      "name": "Français",
      "lng": "fr"
    },
      {
      "name": "Italiano",
      "lng": "it"
    }
  ]

  return <LanguageSwitcher languages={allLanguages} />

## Responsiveness

The component was built according to the principles of Responsive Web Design (see <a href="?path=/docs/guidelines-responsive-web-design--page">dedicated guideline</a>) in particular thanks to the use of media queries and a responsive grid.  
This allows the component to adapt to any screen size, from the smallest phone to a large desktop screen or television.

## Internationalization

`LanguageSwitcher` is provided with its defaults translation files (`languageSwitcher_en.json` and `languageSwitcher_fr.json`).  
It is possible to overwrite the translations or to add new translation keys if needed.  
Here are the keys and their english translations:

##### **`languageSwitcher_en.json`**

{
  "languages": "Languages:"
}

Example of translation replacement or insertion:

- the file name must be the same, so here it has to be `languageSwitcher_en.json`
- the file format must be identical (same key names, curly brackets...)
- translation can be replaced by your own (overwrite)
- new key with associated translation can be added (extension)

##### **`languageSwitcher_en.json`**

{
  "languages": "Update with your own translation here", // Translation overwrite
  "modify-language": "Write your own translation here" // Translation extension
}

Tsx usage:

<p>{t('languageSwitcher:languages')}</p>
<p>{t('languageSwitcher:languages.modify-language')}</p>

The component was built according to the internationalization implementation: see <a href="?path=/docs/guidelines-internationalization--page">dedicated guideline</a>.

## Prerequisites

`LanguageSwitcher` is designed to be used on dark backgrounds because of its white text color.

```





