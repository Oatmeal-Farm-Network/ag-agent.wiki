```mermaid
   flowchart TD
    subgraph UserSide
        User[👤 User]
        Client[📱 Client App]
    end

    subgraph Gateway
        APIGW[🚪 API Gateway]
        Auth[🔑 Authentication]
    end

    subgraph Databases
        CosmosUser[🗄️ Cosmos DB (Users)]
        CosmosMeta[🗄️ Cosmos DB (Meta)]
    end

    Blob[📦 Blob Storage]
    SB[✉️ Azure Service Bus]
    Func[⚡ Azure Function (AI Worker)]
    MCP[🧠 MCP Host]
    Speech[🎤 Speech Service]
    Search[🔍 Azure AI Search]
    Notify[🔔 Notification Service]

    %% Flow 2: User Authentication
    User --> Client
    Client --> APIGW
    APIGW --> Auth
    Auth --> CosmosUser

    %% Flow 3: Sync File Upload
    Client --> APIGW
    APIGW --> Blob
    APIGW --> CosmosMeta

    %% Flow 4: Sync File Retrieval
    Client --> APIGW
    APIGW --> CosmosMeta
    CosmosMeta --> APIGW
    APIGW --> Blob

    %% Flow 5: Async AI Task
    Client --> APIGW
    APIGW --> SB
    SB --> Func
    Func --> MCP

    %% Flow 6: Background AI Processing
    Func --> Speech
    Func --> Search
    Func --> CosmosMeta
    Func --> Blob

    %% Flow 7: Job Notification
    Func --> Notify
    Notify --> Client

