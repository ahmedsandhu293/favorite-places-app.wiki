# Font Family and Weight

This guide describes the custom font family and weight classes available for styling text. Each class uses a specific font weight within the "Manrope" font family.

## Font Weight Classes

These classes apply different font weights, allowing for a variety of text styles, from light to extra bold.

### `fontLight`
- **Description**: Applies the lightest weight in the Manrope font family.
- **Usage**: For subtle or secondary text elements.
- **Font Family**: `manropelight`

### `fontRegular`
- **Description**: Standard weight for regular text.
- **Usage**: For most body text or standard text content.
- **Font Family**: `manroperegular`

### `fontMedium`
- **Description**: Medium weight, slightly heavier than regular.
- **Usage**: For emphasized text that doesn't require full boldness.
- **Font Family**: `manropemedium`

### `fontSemiBold`
- **Description**: Semi-bold weight, offering more emphasis than medium.
- **Usage**: For subheadings or sections requiring a stronger presence.
- **Font Family**: `manropesemibold`

### `fontBold`
- **Description**: Bold weight for important text.
- **Usage**: For headings or important labels needing attention.
- **Font Family**: `manropebold`

### `fontExtraBold`
- **Description**: The heaviest weight, providing maximum emphasis.
- **Usage**: For main headings or key content where emphasis is essential.
- **Font Family**: `manropeextrabold`

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { useTheme } from '~/src/theme/ThemeContext';

const index = ()=>{
 const { fonts } = useTheme();
 return(
  <View>
   <Text style={[fonts.fontBold]}>Hello World!</Text>
  </View>
)}

