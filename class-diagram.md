Welcome to the NetworkingInCPP!

![NetworkingInCPP_class_diagram](https://github.com/user-attachments/assets/b7b72230-55d4-4388-9d4d-13338a81007d)

In order to create or modify this diagram you'll need to create an .svg (or other format) file using the following code and than reupload. unlike the case of mermaid, github does not render plantUML.

Here is the plantUML code for this class diagram.

<div hidden>

    @startuml NetworkingInCPP_class_diagram
    skinparam linetype polyline
    together{
        class tsdeque_message_T
        class connection_message_T
    }

    together{
        class tsdeque_owned_message_T
        class connection_owned_message_T
    }
    
    class message_header_T
    class owned_message_T
    class message_T

    class server_T
    class client_T


    message_T <-d- owned_message_T
    message_header_T <-d- message_T

    tsdeque_owned_message_T <-d- connection_owned_message_T
    tsdeque_owned_message_T <-- server_T
    connection_owned_message_T --o server_T
    
    
    tsdeque_message_T <-d- connection_message_T
    tsdeque_message_T <-- client_T
    connection_message_T <-- client_T

    tsdeque_owned_message_T o-- owned_message_T
    owned_message_T ..> connection_owned_message_T

    tsdeque_owned_message_T -[hidden]r- message_T
    tsdeque_message_T o-l- message_T
    
    @enduml

</div>