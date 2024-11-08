## Line Height Properties

| Class         | Line Height    |
|---------------|----------------|
| `lineHeight14`| line-height: 14px;  |
| `lineHeight16`| line-height: 16px;  |
| `lineHeight17`| line-height: 17px;  |
| `lineHeight20`| line-height: 20px;  |
| `lineHeight22`| line-height: 22px;  |
| `lineHeight24`| line-height: 24px;  |
| `lineHeight25`| line-height: 25px;  |
| `lineHeight26`| line-height: 26px;  |
| `lineHeight28`| line-height: 28px;  |
| `lineHeight31`| line-height: 31px;  |
| `lineHeight32`| line-height: 32px;  |
| `lineHeight36`| line-height: 36px;  |

---

## Example Usage

```javascript
import { useTheme } from '~/src/theme/ThemeContext';

const index = ()=>{
 const { fonts } = useTheme();
 return(
  <View>
   <Text style={[fonts.lineHeight28]}>Hello World!</Text>
  </View>
)}
