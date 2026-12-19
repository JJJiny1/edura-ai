# Edura AI v2.0 · 待部署整合包

以下载目录中的 Edura_AI_Stage7_Science_PureReading_v1.8.html 为基础，保留 47 节科学课程、互动动画、原版分级纯英语阅读和主要界面。加入真实邮箱密码登录、学生独立记录、教师创建／重设密码／停用／启用学生和查看完成章节数。不是已经上线的网站。

## 部署

1. 在现有项目 SQL Editor 执行 `supabase/sync.sql`。先备份数据库。脚本不重建现有五张表，保留原记录；v2 使用保留记录键 `edura-v2`，新增版本表。已有其他 record_key 不自动迁入。原本 HTML 的本地演示记录也不自动关联真实学生。
2. 确认 public.profiles 中 teacher01 对应的真实 Auth UUID 的 role 为 teacher；登录需要该 Auth 用户的邮箱和密码，用户名不能直接当邮箱使用。不要把密码发到聊天。
3. 确认 profiles 开启 RLS，学生只能读自己，教师可读所有；学生不可新增／修改／删除 profiles。脚本撤销表级写入权限。部署前还须检查原有列级授权及 SECURITY DEFINER 函数，确保没有其他路径让学生修改 role。现有 private.is_teacher 函数应固定 search_path，避免递归读取 profiles 的策略。
4. 五张学习表须仍然启用 RLS：自己的 CRUD，教师只读全部。脚本为 v2 记录增加直接写入保护，所有 v2 写入须经过 edura_sync。该函数不接受 user_id，始终使用 Auth 当前用户，五部分记录和版本号在单个事务内提交。
5. 在 Edge Functions 新建 `manage-students`，复制 `supabase/functions/manage-students/index.ts` 后部署。保持 Verify JWT 开启；代码额外通过 getUser 验证身份，再从数据库读取教师角色。使用平台的 SUPABASE_URL 和 SUPABASE_SERVICE_ROLE_KEY 环境变量；后者只在服务器使用，不能放进 HTML。
6. 设置函数 Secret：`ALLOWED_ORIGINS` 为网站完整来源，例如 `https://edura.example.com`。多个来源用英文逗号分隔，无路径、无尾斜杠。部署后测试本项目 JWT 验证兼容性；不要为解决 401 直接取消身份验证。
7. 将 `Edura-AI-v2.html` 上传到可信 HTTPS 静态托管（可重命名 index.html）。不要直接双击 file:// 使用；该方式无法匹配来源限制。HTML 已填入用户提供的项目地址和公开 Publishable key。
8. 再确认公开注册关闭。先使用专门的合成测试邮箱创建学生，完成下面测试后再交付使用。

也可使用 Supabase CLI，在本目录登录并链接项目，然后部署：

```sh
supabase login
supabase link --project-ref kpkholbxvpzgfwrrzpke
supabase secrets set ALLOWED_ORIGINS=https://你的实际网站域名
supabase functions deploy manage-students
```

## 同步行为

登录成功后读云端，学习修改先保留当前账号、当前页面的本地待同步备份，约 1.2 秒后发送；每 20 秒检查更新，返回页面也检查。令牌只放当前页面内存，刷新页面须重新登录。退出前须完成同步。浏览器清除存储会删除未上传备份。

服务器锁定当前用户版本；另一个设备先提交时，当前提交被拒绝，不会静默覆盖。冲突时暂停计时、停止自动同步，允许下载本地与云端两份 JSON，然后明确选择云端或本机版本。选择本机意味着主动替换云端五部分记录；若再次发生并发修改，将再次提示冲突。不自动合并学习时间、答题次数或错题。

不同页面使用不同备份键；登录时可恢复另一个页面留下的备份，恢复后请停止旧页面编辑。备份包含学习记录，请妥善保存。首次加载、请求中途产生的新修改、断网重试均保留待同步状态。教师浏览名单不会切换成学生身份或修改学生学习记录。

## 账号管理边界

创建接口只写 student 角色，不接受调用者指定角色。管理接口仅允许对现有 student 重设密码、停用或启用，不提供删除、升为教师或教师账号管理。学生通过邮箱登录。默认 grade=7；当前界面未提供修改姓名／年级。

初始密码至少 12 位。当前未实现首次登录强制改密、管理员操作审计、应用级限流和完整班级分组；正式规模使用前应补充。接口不会记录或返回密码；通过独立安全渠道把初始密码交给学生。

停用会禁止后续认证；本包同步函数也检查 banned_until。其他既有 RLS 读取策略可能仍接受尚未到期的旧令牌，不能声称停用立即撤销全部访问。若需要即时禁止所有读取，应在原有五表和 profiles 的 RLS 中统一检查停用状态，再实际测试。

## 必须在项目内验收（尚未执行）

仅使用合成账号和虚构学习记录，不使用真实学生资料：

- 未登录、伪造／过期令牌不能管理学生；学生令牌调用教师接口应 403。
- 学生不能读取另一学生五张表记录，不能修改 profiles.role，也不能直接写 edura-v2 记录。
- 教师能创建学生、查看学生章节数、重设密码及停用／启用；学生不能管理任何账号，教师也不能通过此接口管理另一教师。
- 同一合成学生在两台设备同时修改：一方成功，另一方明确冲突；两份备份正确，选择云端／本机均符合提示。
- 断网修改、重新联网、令牌刷新、刷新页面后重新登录恢复待同步记录、退出再登录另一学生，均无记录丢失或串号。
- 验证现有 profiles 触发器、唯一约束和 grade 类型与账号创建接口兼容。创建失败时测试 Auth 回滚；回滚失败将返回需人工清理的 UUID。
- 手机和平板检查动画、纯阅读排版、教师表单和冲突提示；测试持久存储禁用或容量不足时的错误显示。

## 本地验证结果与限制

已通过 JavaScript 语法解析，以及使用合成数据的逻辑检查：47 节课程、阅读库存在、成功提交清除待同步标志、冲突保留本机内容、断网保留待同步记录、按 Auth UUID 隔离备份、五表映射、学生教师界面拒绝访问。

未部署数据库脚本或 Edge Function；没有管理凭证和测试账号，未执行真实登录、RLS、SQL 运行、跨设备、邮件或浏览器视觉验收。不能据此认定已达到生产上线条件。未向项目发送学生记录。

官方依据：
- [Edge Function 身份验证](https://supabase.com/docs/guides/functions/auth)
- [服务器端账号管理与密钥边界](https://supabase.com/docs/reference/javascript/auth-admin-updateuserbyid)
- [Edge Function 环境变量](https://supabase.com/docs/guides/functions/secrets)
