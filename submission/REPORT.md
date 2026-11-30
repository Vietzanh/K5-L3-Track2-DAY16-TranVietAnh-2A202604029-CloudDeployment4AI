# Báo cáo Day 16 · Triển khai chatbot trên cloud

Học viên: Trần Việt Anh · MSSV 2A202604029

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) · ECR + ECS Fargate + CloudWatch |
| Tên lab và Region | `day16-2a202604029-tf` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:90fec08c5f55b8910f3f17440b04bf06d8d7a502fcd4deef105fb07e4bde647a` |

Region là `ap-southeast-2` vì tài khoản AWS cá nhân (mô hình "project" mới của AWS) chỉ cho phép dịch vụ ở region đã chọn cho project. Chi tiết ở mục cuối.

## Deploy và kiểm chứng API

Dịch vụ chạy trên ECS Fargate. Trích từ `deploy-tf` (đã che account ID):

```text
aws_ecs_service.chatbot[0]: Modifications complete after 1m17s [id=arn:aws:ecs:ap-southeast-2:<ACCOUNT_ID>:service/day16-2a202604029-tf/chatbot]
Apply complete! Resources: 1 added, 1 changed, 1 destroyed.
ecs_cluster = "day16-2a202604029-tf"
log_group = "/ecs/day16-2a202604029-tf"
Deployed v1 (sha256:90fec08c5f55b8910f3f17440b04bf06d8d7a502fcd4deef105fb07e4bde647a). Run aws/lab.sh endpoint to get the task URL.
```

Task trên cloud khởi động với đúng release, provider và model (CloudWatch):

```text
2026-11-30T14:47:58.869Z ecs/chatbot/dfd0fc01cb46464b93ede3063e60d768 INFO: agent_ready version=v1 provider=gemini model=gemini-3.5-flash-lite
```

Kết quả `./aws/lab.sh verify`, gồm `/healthz`, `/version` và `/chat`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "467cdbc2a2df444bbd7db9c03717dd39", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS) gồm các bước chính sau:\n\n1. **Lưu trữ Image:** Đẩy container image của chatbot lên **ECR** (Elastic Container Registry).\n2. **Cấu hình & Quản lý Secret:** Cung cấp các thông tin xác thực (credentials/API keys) khi container khởi động, đảm bảo giấu giá trị của chúng khỏi image và log ứng dụng.\n3. **Lên lịch dịch vụ (Scheduling):** Sử dụng **ECS** (Elastic Container Service) để quản lý và lên lịch chạy dịch vụ.\n4. **Cung cấp tài nguyên tính toán (Compute):** Chạy container bằng **AWS Fargate** (không cần quản lý server ảo).\n5. **Giám sát:** Gửi toàn bộ log của ứng dụng về **CloudWatch** để theo dõi."}
```

- Health check: `status: ok`
- Release, provider và model trong `/chat` khớp `/version`: `v1`, `gemini`, `gemini-3.5-flash-lite`
- Câu trả lời thật từ model, có dùng tool `lookup_lab_topic` (nội dung khớp ghi chú `aws` của tool)
- `request_id` trong response: `467cdbc2a2df444bbd7db9c03717dd39`

## Đối chiếu log

Dòng `chat_ok` trong CloudWatch Logs (log group `/ecs/day16-2a202604029-tf`, lấy bằng `./aws/lab.sh logs`):

```text
2026-11-30T14:51:47.602Z ecs/chatbot/dfd0fc01cb46464b93ede3063e60d768 INFO: chat_ok request_id=467cdbc2a2df444bbd7db9c03717dd39 version=v1 latency_ms=2620 tool_calls=2
```

| Trường | Response (`DAY16_SMOKE`) | Log (`chat_ok`) |
| --- | --- | --- |
| `request_id` | `467cdbc2a2df444bbd7db9c03717dd39` | `467cdbc2a2df444bbd7db9c03717dd39` ✅ |
| Release | `v1` | `version=v1` ✅ |
| Tool calls | — | `tool_calls=2` |
| Latency | — | `latency_ms=2620` |

Log stream `ecs/chatbot/dfd0fc01…` trùng với task đã ghi `agent_ready` ở trên, nên request này do container trên ECS Fargate xử lý.

## Danh tính, đường request và secret

**Danh tính deploy.** Là IAM user `day16-lab` trong tài khoản AWS cá nhân, dùng qua profile AWS CLI `day16-sandbox`. Danh tính này chạy Terraform để tạo VPC, ECR, ECS, IAM role và log group. Nó cũng push image lên ECR (`docker login` bằng `ecr get-login-password`) và ghi key vào SSM Parameter Store. Danh tính này chỉ dùng trên máy học viên và không đi vào container.

**Danh tính runtime.** Là ECS task execution role `day16-2a202604029-tf-execution`. Chỉ service `ecs-tasks.amazonaws.com` của cùng account được assume role này. Role có quyền tối thiểu:
- `ecr:GetAuthorizationToken` (action này không hỗ trợ giới hạn theo resource, nên dùng `*`)
- `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`, chỉ trên repo của lab
- `logs:CreateLogStream`, `logs:PutLogEvents`, chỉ trên log group của lab
- `ssm:GetParameters`, chỉ trên đúng ARN của parameter chứa key

Code chatbot không gọi AWS API nên task không cần task role.

**Đường request.** Request đi theo thứ tự sau:
1. Máy học viên gọi HTTP tới `http://<public IPv4 của task>:8080` qua Internet.
2. Internet Gateway và route table của VPC (2 subnet public ở 2 AZ) đưa request tới task.
3. Security group chỉ cho TCP 8080 đi vào từ IPv4 `/32` của học viên.
4. Container FastAPI/uvicorn nhận request, rồi agent LangChain gọi tool `lookup_lab_topic`.
5. Container gọi Gemini API qua HTTPS. Security group chỉ mở outbound TCP 443.

Log stdout của container đi qua driver `awslogs` vào CloudWatch Logs. Task definition trỏ tới image bằng digest, không dùng tag.

**Secret.** Key nằm trong `.env` trên máy học viên. `lab.sh` ghi key vào SSM Parameter Store dạng `SecureString` tại `/day16/terraform/day16-2a202604029-tf/<state-lineage>/llm-api-key/gemini`. Task definition khai báo `secrets` trỏ tới ARN đó. Khi task khởi động, ECS dùng execution role để đọc parameter và đưa giá trị vào biến môi trường `LLM_API_KEY` của container.

Key không nằm trong image, không nằm trong log, và không nằm trong Terraform state (state chỉ lưu ARN).

## Dọn tài nguyên

Lệnh dọn chạy cùng profile, region và `LAB_NAME` đã dùng khi deploy:

```bash
export AWS_PROFILE=day16-sandbox AWS_REGION=ap-southeast-2 LAB_NAME="day16-2a202604029-tf"
./aws/lab.sh destroy-tf
```

Kết quả:

```text
aws_vpc.lab: Destruction complete after 1s

Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202604029-tf
```

Sau đó học viên kiểm tra lại bằng AWS CLI (chỉ đọc) ở `ap-southeast-2`:

| Tài nguyên | Kết quả |
| --- | --- |
| ECS cluster | `INACTIVE` (đã xóa) |
| ECR repo | `RepositoryNotFoundException` |
| Parameter SSM `/day16/…` | 0 |
| Log group `/ecs/day16-2a202604029-tf` | 0 |
| VPC của lab | 0 |

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần L4 (`v1 → v2 → v1`).

Các bước bị chặn trong quá trình làm và cách xử lý (không sửa code của lab):

| Bước | Thông báo lỗi | Nguyên nhân và cách xử lý |
| --- | --- | --- |
| `deploy-tf` ở `us-east-1` | `UnauthorizedOperation ... ec2:DescribeAvailabilityZones with an explicit deny in a service control policy` | Tài khoản AWS mới ở gói Free, có SCP do AWS quản lý gắn vào project. Học viên nâng lên gói Paid và đặt spend limit. Kiểm tra từng region thì chỉ `ap-southeast-2` (region của project) cho phép EC2/ECR/ECS/SSM, nên deploy ở đó. |
| Google Cloud (phương án thay thế) | `Billing setup can't be completed [OR_BACR2_59]` | Không tạo được billing account, nên chọn lại AWS. Không có tài nguyên Google Cloud nào được tạo. |
| `verify` với provider `claude` | `502`; log ghi `chat_failed ... error_type=AnthropicInvalidRequestError` | Gọi trực tiếp API trả về `400 – Your credit balance is too low`. Key hợp lệ nhưng tài khoản API chưa có credit, nên đổi sang Gemini. |
| `verify` với `gemini-3.1-flash-lite` | `502`; log ghi `chat_failed ... error_type=GoogleAPIError` | Chạy cùng image bằng Docker local thì tái hiện được lỗi: `503 UNAVAILABLE – This model is currently experiencing high demand`. Đổi sang `gemini-3.5-flash-lite`, model này chạy ổn định. |
| Chạy `lab.sh` trên Windows (Git Bash) | Output CRLF, Git Bash tự đổi đối số `/day16/...` thành đường dẫn Windows (`ParameterName must be a fully qualified name`) | Dùng wrapper cục bộ cho `python3`, `aws` và `jq` để bỏ `\r` và tắt chuyển đổi đường dẫn. Không thay đổi file nào của repo. |
