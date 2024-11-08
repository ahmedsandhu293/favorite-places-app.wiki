| Class            | Properties                           |
|------------------|-------------------------------------|
| `center`         | `alignItems: 'center'`, `justifyContent: 'center'` |
| `alignItemsCenter` | `alignItems: 'center'`           |
| `alignItemsStart`  | `alignItems: 'flex-start'`       |
| `alignItemsEnd`    | `alignItems: 'flex-end'`         |
| `alignItemsStretch`| `alignItems: 'stretch'`          |


---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.fill, CSS.flexGrow1, CSS.alignItemsCenter]}>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}