# Custom Theme Documentation

## Overview
This custom theme implementation offers a flexible and responsive design system for a React Native app. It supports automatic color scheme adaptation (light/dark mode), provides centralized access to theme settings, and includes a CSS styling module for a uniform style across components.

## Components and Utilities

### `ThemeContext`
`ThemeContext` is created with default values:
- `fonts`: Typography settings imported from the `Typography` module.
- `colors`: Initial color values retrieved by calling `getThemeColors()`.
- `CSS`: Style settings that include a set of predefined widths, heights, gaps, and layout configurations, imported from the `CSS` module.

### `ThemeProvider`
The `ThemeProvider` wraps the entire app, making theme colors, fonts, and CSS styles accessible to all components within the app.

- **Props**:
  - `children`: Components that will have access to the theme context.

- **Logic**:
  - Uses the device’s color scheme (`light` or `dark`) through `useColorScheme()`.
  - Listens for color scheme changes and updates the theme by calling `switchTheme` from `useThemeStore()`.
  - Memoizes `themeData`, which includes `fonts`, `colors`, and `CSS`, for optimized performance.

- **Usage**:
  - Wrap the app in `ThemeProvider` at the root level to provide theme context to all children.

### `useTheme` Hook
The `useTheme` hook retrieves the current theme values from `ThemeContext`, including fonts, colors, and CSS.

- **Usage**:
  - Call `useTheme` in any component to access `fonts`, `colors`, and `CSS` properties directly.

## Dependencies
- **`useColorScheme`** from `react-native`: Detects the device’s color scheme and adapts the theme accordingly.
- **`useThemeStore`** from Zustand (`~/src/theme/zustand`): Manages theme state and allows switching between themes.
- **`getThemeColors`** frnom `~core/actions/AppAction`: Fetches color settings dynamically.
- **`Typography`**: Manages typography styles.
- **`CSS`** from `~/src/theme/styles`: Provides a custom CSS configuration, including width, height, gap, layout, and flexbox utilities for consistent design.

## How It Works

1. **System Color Scheme Detection**  
   On load and on system color scheme changes, `useEffect` triggers, adjusting the theme to match the device’s current mode.

2. **Theme Memoization**  
   `themeData` is memoized with `React.useMemo`, recalculating only when `colors` change, enhancing performance.

3. **CSS Utility**  
   The `CSS` import includes various predefined utility styles, such as width, height, and gap settings. It standardizes dimensions and layouts across components, promoting a cohesive design. You can access these styles via `useTheme`.

4. **Theme Access**  
   `ThemeProvider` provides `themeData` to all wrapped components, making `fonts`, `colors`, and `CSS` accessible through `useTheme`.

- [Spacing](Spacing)

- [Margin Padding](Margin-Padding)

- [Flex Box](Flex-Box)
  - [Flex](Flex) 
  - [Flex Grow](Flex-Grow) 
  - [Flex Direction](Flex-Direction) 
  - [Align Items](Align-Items) 
  - [Align Self](Align-Self) 
  - [Justify Content](Justify-Content) 

- [Typography Classes](Typography-Classes)
  - [Font Size](Font-Size) 
  - [Font Weight](Font-Weight) 
  - [Line Height](Line-Height) 
  - [Text Color](Text-Color) 
  - [Text Align](Text-Align)

- [Background Colors](Background-Colors)

- [Border](Border)
  - [Border Colors](Border-Colors)
  - [Border Width](Border-Width)
  - [Border Radius](Border-Radius)

- [Position](Position)

- [Overflow](Overflow)

- [Z Index](Z-Index)

- [Top Right Bottom Left](Top-Right-Bottom-Left)

- [Width](Width)

- [Height](Height)

- [Size](Size)

- [Gap](Gap)



## Example Usage
In any component, you can use `useTheme` to retrieve `fonts`, `colors`, and you can import CSS utilities for consistent styling.


```javascript
import React from 'react';
import { Text, View } from 'react-native';
import { useTheme } from '~/src/theme/ThemeProvider';
import { CSS } from '~/src/theme/styles';

const SampleComponent = () => {
  const { fonts} = useTheme();

  return (
    <View>
      <Text style={[fonts.text20, CSS.colorBlack]}>Hello, World!</Text>
    </View>
  );
};

