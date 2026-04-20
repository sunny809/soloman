# Architecture Map

UI Layer
$\downarrow$
State Model (RequestState / ResponseState)
$\downarrow$
Request Engine
$\downarrow$
Browser APIs (fetch, IndexedDB)

规则：
- UI 不直接调用fetch
- Storage永远不知道UI存在
- Request Engine不保存状态