##### MVC
- below interface, application logic + data process
- MVC detach presentation from logic and data
    - Model : encapsulate DATA
    - View : cover presentation
    - Controller : manage LOGIC

#### TargetAction
**how Controller interacts with View**
- IBAction :  when events happen in view, view object invokes controller object method.
- IBOutlet : controller object controls view object's properties.

#### Subclassing
- inheriting from super-class
- additional properties and methods can exist

#### Delegate
Without subclassing, one class carries out many roles.
