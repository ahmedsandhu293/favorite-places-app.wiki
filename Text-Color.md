## Common Text Colors

| Class                   | Color Value                       |
|-------------------------|-----------------------------------|
| `colorWhite`             | `color: Colors.white;`            |
| `colorDarkBlue`          | `color: Colors.DarkBlue;`         |
| `colorPastelBlue`        | `color: Colors.pastelblue;`       |
| `colorGrayText`          | `color: Colors.grayText;`         |
| `colorGreenText`         | `color: Colors.greenText;`        |
| `colorRedText`           | `color: Colors.redText;`          |
| `colorLightHeadingText`  | `color: Colors.lightHeading;`     |
| `colorError`             | `color: Colors.error;`            |
| `colorDisabled`          | `color: Colors.disabledColor;`    |
| `colorUnFocused`         | `color: Colors.unFocusedBorder;`  |
| `colorBlack`             | `color: #000000;`                 |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}
