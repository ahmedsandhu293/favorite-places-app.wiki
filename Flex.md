## Flex

| Class    | Property   |
|----------|------------|
| `fill`   | flex: 1    |
| `noFlex` | flex: 0    |

**Note: If you want to use flex: 1, make sure to implement CSS.flexGrow1 class as well with CSS.fill**

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.fill, CSS.flexGrow1]}>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}

