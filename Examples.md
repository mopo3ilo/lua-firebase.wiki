```lua
local fb = require('firebase'):new('my-project')
assert(fb.auth:auth_legacy('pei6phah4oow9Uloosai0aiheD2IXoo4eiC0Aik7'))
local users = fb.database:read('/users')
for id, user in pairs(users) do
  print(id, user.descr, user.avatar)
  fb.storage:download('/' .. user.avatar, string.format('avatars/&s.jpg', id))
end
```
