The project includes:
- ASP.Net 5 WebAPI.
- Entity Framework Core MySQL.
- Unit Of Work and Repository design pattern.
- Three tiers architecture.
- JWT Authentication.
- ReactJs for front-end
- Ant-design

* When the first times inits the project, you need to:
-  Run the SQL script in the file "init DB.sql" of root folder to create DB.
-  Update connection string.
- Create new role (Admin, User) by "await _roleService.AddRoleAsync('User')".
- Update the BASE_API_URL value of src/shared/constants/app-const.ts in reactjs project.
