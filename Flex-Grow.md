## Flex Grow

| Class       | Property     |
|-------------|--------------|
| `flexGrow1` | flexGrow: 1  |
| `flexGrow2` | flexGrow: 2  |
| `flexGrow3` | flexGrow: 3  |
| `flexGrow4` | flexGrow: 4  |
| `flexGrow5` | flexGrow: 5  |
| `noGrow`    | flexGrow: 0  |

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

