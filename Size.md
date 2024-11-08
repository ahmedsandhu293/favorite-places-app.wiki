| Class    | Property                            |
|----------|-------------------------------------|
| `fullSize` | height: '100%', width: '100%'      |
| `size20`   | width: wp('20%'), height: hp('9%') |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

import GrowIcon from '~/assets/icons/GrowIcon';

const index = ()=>{
 return(
  <View style={CSS.size20}>
    <GrowIcon />
  </View>
)}
