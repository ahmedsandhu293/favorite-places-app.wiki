# Spacing Styles

| Class Name               | Description                        |
|--------------------------|------------------------------------|
| `mainPadding`             | Horizontal padding using `H5` spacing.      |
| `primaryHorizontalPadding`| Horizontal padding using `H4` spacing.      |
| `bottomButtonPadding`     | Horizontal padding using `H5` spacing.      |
| `mxAuto`                  | Centers content horizontally.               |
| `mx5_9`                   | Horizontal margin using `H5_9` spacing.     |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.mainPadding]}>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}
