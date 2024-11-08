## Properties

| Class       | Font Size                    |
|-------------|------------------------------|
| `text12`    | fontSize: 12,                 |
| `text14`    | fontSize: 14,                 |
| `text16`    | fontSize: 16,                 |
| `text16_5`  | fontSize: 16.5,               |
| `text17`    | fontSize: 17,                 |
| `text17_2`  | fontSize: 17.2,               |
| `text18`    | fontSize: 18,                 |
| `text19`    | fontSize: 19,                 |
| `text19_2`  | fontSize: 19.2,               |
| `text20`    | fontSize: 20,                 |
| `text22`    | fontSize: 22,                 |
| `text24`    | fontSize: 24,                 |
| `text28`    | fontSize: 28,                 |
| `text30`    | fontSize: 30,                 |
| `text31`    | fontSize: 31,                 |
| `text32`    | fontSize: 32,                 |
| `text36`    | fontSize: 36,                 |
| `text38`    | fontSize: 38,                 |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { useTheme } from '~/src/theme/ThemeContext';

const index = ()=>{
 const { fonts } = useTheme();
 return(
  <View>
   <Text style={[fonts.text20]}>Hello World!</Text>
  </View>
)}
