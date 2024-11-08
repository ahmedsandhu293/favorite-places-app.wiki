| Class              | Position Property     |
|--------------------|-----------------------|
| `positionAbsolute` | position: 'absolute'  |
| `positionRelative` | position: 'relative'  |


---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.positionRelative]}>
   <Text style={[CSS.positionAbsolute]}>Hello World!</Text>
  </View>
)}