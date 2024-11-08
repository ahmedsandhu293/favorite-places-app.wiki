## Line Height Properties

| Class         | React Native Property    | Value            |
|---------------|--------------------------|------------------|
| `lineHeight14`| `lineHeight`             | `14`             |
| `lineHeight16`| `lineHeight`             | `16`             |
| `lineHeight17`| `lineHeight`             | `17`             |
| `lineHeight20`| `lineHeight`             | `20`             |
| `lineHeight22`| `lineHeight`             | `22`             |
| `lineHeight24`| `lineHeight`             | `24`             |
| `lineHeight25`| `lineHeight`             | `25`             |
| `lineHeight26`| `lineHeight`             | `26`             |
| `lineHeight28`| `lineHeight`             | `28`             |
| `lineHeight31`| `lineHeight`             | `31`             |
| `lineHeight32`| `lineHeight`             | `32`             |
| `lineHeight36`| `lineHeight`             | `36`             |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { useTheme } from '~/src/theme/ThemeContext';

const index = ()=>{
 const { fonts } = useTheme();
 return(
  <View>
   <Text style={[fonts.lineHeight28]}>Hello World!</Text>
  </View>
)}
