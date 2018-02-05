Create Firebase instance
```lua
local fb = require('firebase'):new('my-project')
```
Auth with legacy Firebase database token
```lua
assert(fb.auth:auth_legacy('pei6phah4oow9Uloosai0aiheD2IXoo4eiC0Aik7'))
```
Auth with user email
```lua
assert(fb.auth:auth_legacy('Yohph5choh2iePeig4chiephooleegae2Shaetoo', 'project-user@gmail.com', 'oHaheiv8', true))
```
Auth with service account file
```lua
assert(fb.auth:auth_service_account('my-project-firebase-adminsdk-ohhe6-peudiquoo2.json'))
```
Get all users
```lua
local users = fb.database:read('/users')
```
Get all users with sort by first name
```lua
local users = fb.database:read('/users', { orderBy = 'first_name' })
```
Get users with 'Tom' as first name
```lua
local users = fb.database:read('/users', { orderBy = 'first_name', equalTo = 'Tom' })
```
Print users id, first name, avatar filename, download avatar file and remove bad user
```lua
for id, user in pairs(users) do
  if user.last_name == 'Hardy' then
    fb.database:remove(string.format('/users/%s', user.last_name))
  else
    print(id, user.first_name, user.avatar)
    fb.storage:download('/' .. user.avatar, string.format('avatars/&s.jpg', id))
  end
end
```