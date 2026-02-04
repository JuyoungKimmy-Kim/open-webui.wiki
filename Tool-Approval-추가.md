<img width="1115" height="594" alt="image" src="https://github.com/user-attachments/assets/efa39493-fc6d-43f8-940b-ab2cf134cf4f" />


```
● @startuml                                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                          
  actor User                                                                                                                                                                                                                                                                              
  participant Frontend                                                                                                                                                                                                                                                                    
  participant Socket                                                                                                                                                                                                                                                                      
  participant Backend                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                                          
  Backend -> Socket : "이 Tool 써도 돼?"                                                                                                                                                                                                                                                  
  Socket -> Frontend : 승인 요청 전달                                                                                                                                                                                                                                                     
  Frontend -> User : 다이얼로그 표시                                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                                          
  User -> Frontend : 승인/거부 선택                                                                                                                                                                                                                                                       
  Frontend -> Socket : 응답 전달                                                                                                                                                                                                                                                          
  Socket -> Backend : callback 반환                                                                                                                                                                                                                                                       
                                                                                                                                                                                                                                                                                          
  alt 승인                                                                                                                                                                                                                                                                                
      Backend -> Backend : Tool 실행                                                                                                                                                                                                                                                      
  else 거부                                                                                                                                                                                                                                                                               
      Backend -> Backend : Tool 건너뜀                                                                                                                                                                                                                                                    
  end                                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                                          
  @enduml                                       
```

Backend에서 AI가 tool을 실행하려고 하면, socket을 통해 Frontend에 "이 tool 실행해도 될까요?"라는 승인 요청을 보냅니다. 이때 socket 연결이 계속 유지되고 있기 때문에 Backend는 연결을 끊지 않고 사용자의 응답을 기다릴 수 있습니다. 사용자가 화면에 뜬 다이얼로그에서 승인 또는 거부     
  버튼을 누르면, 그 응답이 callback을 통해 Backend로 전달됩니다. Backend는 이 응답을 받아서 승인이면 tool을 실행하고, 거부면 tool 실행을 건너뜁니다.   

---

```uml
  @startuml HITL Tool Approval Flow

  title Human-in-the-Loop (HITL) Tool Approval System

  skinparam sequenceMessageAlign center
  skinparam responseMessageBelowArrow true

  actor User
  participant "Frontend\n(Svelte)" as Frontend
  participant "WebSocket\n(Socket.IO)" as WS
  participant "Middleware\n(process_chat_response)" as Middleware
  participant "ApprovalManager\n(hitl.py)" as HITL
  participant "LLM\n(OpenAI/etc)" as LLM
  participant "Tool\n(Function/MCP)" as Tool

  == 1. 사용자 메시지 전송 ==
  User -> Frontend: 메시지 입력
  Frontend -> Middleware: POST /chat/completions

  == 2. LLM 응답 (Tool Call 포함) ==
  Middleware -> LLM: 메시지 전송
  LLM --> Middleware: tool_calls 응답\n(tool_name, arguments)

  == 3. Tool Call 파싱 ==
  Middleware -> Middleware: tool_function_params 파싱\n(JSON → dict)

  == 4. HITL 승인 확인 ==
  Middleware -> HITL: check_tool_approval(\n  tool_name,\n  tool_params,\n  metadata\n)

  alt 이미 "Always Allow" 설정됨
      HITL --> Middleware: return True (승인됨)
  else 승인 필요
      == 5. 승인 요청 전송 ==
      HITL -> WS: emit("tool:approval:request", {\n  approval_id,\n  tool_call: {name, arguments},\n  chat_id\n})
      WS -> Frontend: tool:approval:request 이벤트

      == 6. 사용자 승인 UI ==
      Frontend -> User: ToolApprovalModal 표시\n(도구명, 파라미터 표시)

      alt 사용자 응답
          User -> Frontend: "Approve" 클릭
          Frontend -> WS: emit("tool:approval:response", {\n  approval_id,\n  status: "approved"\n})
      else
          User -> Frontend: "Always Allow" 클릭
          Frontend -> WS: emit("tool:approval:response", {\n  approval_id,\n  status: "always_allow"\n})
      else
          User -> Frontend: "Deny" 클릭
          Frontend -> WS: emit("tool:approval:response", {\n  approval_id,\n  status: "denied"\n})
      end

      == 7. 응답 처리 ==
      WS -> HITL: handle_response(ApprovalResponse)
      HITL -> HITL: asyncio.Event.set()\n(대기 해제)

      alt status == "always_allow"
          HITL -> HITL: _chat_allowed[chat_id].add(tool_name)
          HITL --> Middleware: return True
      else status == "approved"
          HITL --> Middleware: return True
      else status == "denied"
          HITL --> Middleware: return False
      else timeout (5분)
          HITL -> WS: emit("tool:approval:timeout")
          HITL --> Middleware: return False
      end
  end

  == 8. Tool 실행 또는 거부 ==
  alt approved == True
      Middleware -> Middleware: allowed_params 필터링
      Middleware -> Tool: execute(filtered_params)
      Tool --> Middleware: tool_result
      Middleware -> LLM: tool_result 전달
      LLM --> Middleware: 최종 응답
      Middleware --> Frontend: 스트리밍 응답
      Frontend --> User: 응답 표시
  else approved == False
      Middleware -> LLM: "Tool execution denied by user"
      LLM --> Middleware: 대체 응답
      Middleware --> Frontend: 스트리밍 응답
      Frontend --> User: 거부 메시지 표시
  end

  @enduml
```

```
@startuml HITL Tool Approval Flow

title Human-in-the-Loop (HITL) Tool Approval System

actor User
participant "Frontend" as FE
participant "Middleware" as MW
participant "Backend\n(LLM/Tool)" as BE

== Chat Request ==
User -> FE: 메시지 입력
FE -> MW: POST /chat/completions
MW -> BE: LLM 호출
BE --> MW: tool_calls 응답

== HITL Approval ==
MW -> MW: tool_params 파싱
MW -> FE: **tool:approval:request**\n(tool_name, arguments)
FE -> User: 승인 모달 표시

alt Approve / Always Allow
    User -> FE: 승인
    FE -> MW: **tool:approval:response**\n(status: approved)
    MW -> MW: allowed_params 필터링
    MW -> BE: Tool 실행
    BE --> MW: tool_result
    MW -> BE: LLM에 결과 전달
    BE --> MW: 최종 응답
else Deny / Timeout
    User -> FE: 거부
    FE -> MW: **tool:approval:response**\n(status: denied)
    MW -> BE: "Tool denied" 전달
    BE --> MW: 대체 응답
end

MW --> FE: 스트리밍 응답
FE --> User: 결과 표시

@enduml
```
<img width="1085" height="673" alt="image" src="https://github.com/user-attachments/assets/b75e95dd-3056-4ab7-bbdb-b28bbc994639" />

