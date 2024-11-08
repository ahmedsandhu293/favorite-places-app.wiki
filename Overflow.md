| Class              | Overflow Property     |
|--------------------|-----------------------|
| `overflowHidden`   | overflow: 'hidden'    |
| `overflowScroll`   | overflow: 'scroll'    |
| `overflowVisible`  | overflow: 'visible'   |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.overflowHidden]}>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}
