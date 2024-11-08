## Properties

| Class       | Font Size                    |
|-------------|------------------------------|
| `text12`    | font-size: 12px;              |
| `text14`    | font-size: 14px;              |
| `text16`    | font-size: 16px;              |
| `text16_5`  | font-size: 16.5px;            |
| `text17`    | font-size: 17px;              |
| `text17_2`  | font-size: 17.2px;            |
| `text18`    | font-size: 18px;              |
| `text19`    | font-size: 19px;              |
| `text19_2`  | font-size: 19.2px;            |
| `text20`    | font-size: 20px;              |
| `text22`    | font-size: 22px;              |
| `text24`    | font-size: 24px;              |
| `text28`    | font-size: 28px;              |
| `text30`    | font-size: 30px;              |
| `text31`    | font-size: 31px;              |
| `text32`    | font-size: 32px;              |
| `text36`    | font-size: 36px;              |
| `text38`    | font-size: 38px;              |

---

## Example Usage

```javascript
import { useTheme } from '~/src/theme/ThemeContext';

const index = ()=>{
 const { fonts } = useTheme();
 return(
  <View>
   <Text style={[fonts.text20]}>Hello World!</Text>
  </View>
)}
