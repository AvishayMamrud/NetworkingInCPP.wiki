Welcome to the NetworkingInCPP!

![NetworkingInCPP_class_diagram](https://github.com/user-attachments/assets/6caaad2e-abf7-47bc-9346-ff350938cb7c)

In order to create or modify this diagram you'll need to create an .svg (or other format) file using the following code and than reupload. unlike the case of mermaid, github does not render plantUML.

Here is the plantUML code for this class diagram.

<div hidden>

    @startuml
    skinparam linetype polyline
    together{
        class "tsdeque<message<T>>" as tsq_msgT
        class "connection<message<T>>" as con_msgT
    }

    together{
        class "tsdeque<owned_message<T>>" as tsq_ownT
        class "connection<owned_message<T>>" as con_ownT
    }
    
    class "message_header<T>" as mheadT
    class "owned<message<T>>" as ownT
    class "message<T>" as msgT

    class "server<T>" as server
    class "client<T>" as client


    msgT <-d- ownT
    mheadT <-d- msgT

    tsq_ownT <-d- con_ownT
    tsq_ownT <-- server
    con_ownT --o server
    
    
    tsq_msgT <-d- con_msgT
    tsq_msgT <-- client
    con_msgT <-- client

    tsq_ownT o-- ownT
    ownT ..> con_ownT

    tsq_ownT -[hidden]r- msgT
    tsq_msgT o-l- msgT
    
    @enduml

</div>