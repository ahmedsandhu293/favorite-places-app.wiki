| Class    | Property |
|----------|----------|
| `gap1`   | gap: 4    |
| `gap2`   | gap: 8    |
| `gap3`   | gap: 12   |
| `gap3_5` | gap: 15   |
| `gap4`   | gap: 16   |
| `gap6`   | gap: 22   |
| `gap10`  | gap: 37   |
| `gap16`  | gap: 64   |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.row, CSS.gap2]}>
   <Text style={[CSS.colorPastelBlue]}>Hello</Text>
   <Text style={[CSS.colorBlack]}>World!</Text>
  </View>
)}