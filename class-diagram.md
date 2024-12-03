Welcome to the NetworkingInCPP!

![NetworkingInCPP](https://github.com/user-attachments/assets/57fbc6ce-4243-4407-824d-439db50f28f7)

In order to create or modify this diagram you'll need to create an .svg (or other format) file using the following code and than reupload. unlike the case of mermaid, github does not render plantUML.

Here is the plantUML code for this class diagram.

<div hidden>

    @startuml NetworkingInCPP
    skinparam linetype polyline
    together{
        class "tsdeque<message<T>>" as tsq_msgT
        class "connection<message<T>>" as con_msgT{
            tsdeque<message<T>>& msgsIn
            tsdeque<message<T>> msgsOut
        }
    }

    together{
        class "tsdeque<owned_message<T>>" as tsq_ownT
        class "connection<owned_message<T>>" as con_ownT{
            tsdeque<owned_message<T>>& msgsIn
            tsdeque<owned_message<T>> msgsOut
        }
    }

    class "message_header<T>" as mheadT{
        T id
        size_t size
    }
    class "message<T>" as msgT{
        message_header<T> header
        vector<uint8_t> body
    }
    class "owned<message<T>>" as ownT{
        connection<owned_message<T>> conn
        message<T> msg
    }

    class "server<T>" as server{
        set<connection<owned_message<T>>> clients
        tsdeque<owned_message<T>> msgsIn
    }
    class "client<T>" as client{
        connection<message<T>> conn
        tsdeque<message<T>> msgsIn
    }


    msgT <-d- ownT
    mheadT <-d- msgT

    tsq_ownT <-d- con_ownT
    tsq_ownT <-- server
    con_ownT --o server

    note as N0
        the server's incoming
        messages tsdeque is
        passed to the conn by
        reference to receive
        and push the messages
        to it
    end note
    N0 -l- server
    N0 -u- con_ownT

    tsq_msgT <-d- con_msgT
    tsq_msgT <-- client
    con_msgT <-- client

    note as N1
        the client's incoming
        messages tsdeque is
        passed to the conn by
        reference to receive
        and push the messages
        to it
    end note
    N1 -r- client
    N1 -u- con_msgT
    N1 -l[hidden]- N0

    tsq_ownT o-- ownT
    ownT .l.> con_ownT

    tsq_ownT -[hidden]r- msgT
    tsq_msgT o-l- msgT
        
    @enduml

</div>