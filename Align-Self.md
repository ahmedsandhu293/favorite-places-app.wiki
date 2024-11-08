| Class           | Properties               |
|-----------------|--------------------------|
| `selfStretch`   | `alignSelf: 'stretch'`   |
| `alignSelfStart`| `alignSelf: 'flex-start'`|
| `alignSelfEnd`  | `alignSelf: 'flex-end'`  |
| `alignSelfCenter` | `alignSelf: 'center'`  |


---

## Example Usage

```javascript
import {View} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
      <View style={[CSS.darkBlueBackGrounnd, CSS.alignSelfCenter, CSS.width6,  CSS.height1_3]}/>
)}