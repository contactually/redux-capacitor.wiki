The EntitiesConfig is the point from which you will
`import { entities } from '/path/to/config'`

This is the configuration file that hooks into redux-capacitor
# Arguments
`configuration` (object): An object with:
1. `schemas`
2. `records`
3. `resourceConfig`
4. `apiClient`

# Example 
```js
import EntitiesConfig, { entities } from 'redux-capacitor'

import { records, schemas } from './records'
import resourceConfig from './resource_config'
import ApiClient from './client'

const SWApiClient = new ApiClient({baseUrl: 'https://swapi.co/api/'})

EntitiesConfig.configure({
  schemas,
  records,
  resourceConfig,
  apiClient: SWApiClient
})

export {
  ApiClient,
  entities
}
```