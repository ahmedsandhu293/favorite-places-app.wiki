| Class                      | Background Color                        |
|----------------------------|-----------------------------------------|
| `bgBlack`                  | backgroundColor: '#000000'              |
| `skyBlueBackGrounnd`       | backgroundColor: Colors.skyBlueBackground |
| `skyBlueLightBackGrounnd`  | backgroundColor: Colors.skyBlueLightBackground |
| `darkBlueBackGrounnd`      | backgroundColor: Colors.DarkBlue        |
| `pastelBlueBackGrounnd`    | backgroundColor: Colors.pastelblue      |
| `colorWhiteBackGrounnd`    | backgroundColor: Colors.white           |
| `colorDarkWhiteBackGrounnd`| backgroundColor: Colors.whiteDark       |
| `colorLightBlackBackGrounnd`| backgroundColor: Colors.blackLight     |
| `unfillBackground`         | backgroundColor: Colors.unfillBackground|
| `bgWhite`                  | backgroundColor: '#fff'                 |
| `bgYellowGradient`         | backgroundColor: Colors.homeGradient[1] |


---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.pastelBlueBackGrounnd>
   <Text style={[CSS.colorWhite]}>Hello World!</Text>
  </View>
)}
