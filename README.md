# Mini Optimistic Rollup — 8주 로드맵

> 작성일: 2026-05-02
> 목표: 8주 안에 동작하는 L2 Rollup MVP 완성 → 한국 블록체인 스타트업 취업
> 접근법: **Vertical Slice + Math-backed Depth**

---

## 0. 프로젝트 개요

### 한 줄 요약
Rust로 작성한 Sequencer + Solidity로 작성한 L1 Bridge/Verifier + Fraud Proof bisection game을 갖춘 미니 Optimistic Rollup. (스트레치: 단일 명령어 ZK validity proof)

### 왜 이 프로젝트인가
- **EVM 갭 해소**: 실제 Solidity + Foundry 실전 경험
- **시스템 깊이 활용**: leveldb-zns에서 쌓은 시스템 감각이 Sequencer 설계에 직결
- **수학 깊이 활용**: SMT, FRI, Hash composition 등에서 차별화된 README/블로그 가능
- **한국 시장 시그널**: "L2 직접 만들어본 학사" 포지션 확보
- **8주 안에 완성 가능한 현실적 스코프**

### 최종 결과물 (Day 56)
1. GitHub repo (코드 + 풀 README + 아키텍처 다이어그램)
2. 5분 데모 비디오
3. 한글 기술 블로그 3편
4. 영문 블로그 1편 + 영문 트위터 스레드 1편
5. 이력서/포트폴리오 업데이트
6. 5개 회사 동시 지원 패키지

---

## 1. 핵심 원칙 (매일 의식할 것)

### 원칙 1: Vertical Slice First
- **Day 7까지 e2e가 동작해야 한다** (모든 게 mock/단순이라도)
- 매주 한 레이어씩 mock → real 교체
- 한 컴포넌트만 완벽하게 만드느라 통합 못 하는 함정 회피

### 원칙 2: Math-backed Depth는 코드가 아니라 "문서"로
- 코드는 vertical slice 속도로 빠르게
- README의 각 섹션에 **"Why this design?"** 항상 포함
- 블로그/트위터에서 수학적 깊이 노출

### 원칙 3: "안다"와 "구현해봤다"의 차이를 인지
- 매 컴포넌트 구현 후 한 번은 프로파일링/엣지케이스 테스트
- 면접 대비: "왜 이 수치인가" 답할 수 있는 디테일 확보

### 원칙 4: 80% 완성이 120% 시도보다 강하다
- 막히면 스코프 줄이기, 절대 데드라인 미루지 않기
- ZK 스트레치는 진짜 스트레치, 못 해도 OK

### 원칙 5: 매주 금요일 = 점검의 날
- 그 주 deliverable이 GitHub에 push됐는가?
- README 업데이트됐는가?
- 다음 주 작업 명확한가?

---

## 2. 기술 스택

### Sequencer (L2)
| 영역 | 도구 | 비고 |
|---|---|---|
| 언어 | Rust (stable) | tokio async runtime |
| RPC | jsonrpsee | JSON-RPC 서버/클라이언트 |
| 이더리움 인터랙션 | alloy-rs | ethers-rs 후속 |
| Hash | sha3, alloy-primitives | keccak256 |
| 직렬화 | serde, rlp | RLP for tx encoding |
| 로깅 | tracing | 구조화된 로그 |
| 테스트 | cargo test, criterion | 단위 + 벤치마크 |

### L1 Contracts
| 영역 | 도구 | 비고 |
|---|---|---|
| 언어 | Solidity 0.8.24+ | |
| 프레임워크 | Foundry (forge, cast, anvil) | Hardhat 사용 X |
| 라이브러리 | OpenZeppelin | Bridge, AccessControl |
| 테스트 | forge test (Solidity 기반) | 95%+ 커버리지 목표 |
| 가스 분석 | forge snapshot, --gas-report | |

### ZK (Week 7 스트레치)
| 영역 | 도구 | 비고 |
|---|---|---|
| Framework | plonky3 또는 risc0 | 단일 명령어만 증명 |
| 검증 | Solidity verifier 자동 생성 | |

### 인프라
- GitHub Actions (CI: cargo test, forge test)
- Excalidraw (아키텍처 다이어그램)
- Mermaid (시퀀스 다이어그램)

---

## 3. Day 0 사전 준비 (오늘/내일 안에)

```bash
# Foundry 설치
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Rust toolchain 확인
rustup update stable
rustup component add rustfmt clippy

# GitHub repo 생성
gh repo create mini-rollup --public --description "Optimistic Rollup MVP in 8 weeks"

# 초기 구조
cargo new --bin mini-rollup
cd mini-rollup
mkdir -p crates/{sequencer,challenger,common,cli}
mkdir -p contracts
forge init contracts --no-commit

# Workspace Cargo.toml 설정
# README에 8 Weeks Roadmap 섹션 push (의지 표명)
```

### Day 0 체크리스트
- [ ] GitHub repo 생성 + 초기 commit push
- [ ] Foundry 설치 및 `forge --version` 확인
- [ ] Rust workspace 구조 생성
- [ ] README에 "8 Weeks Roadmap" 섹션 추가
- [ ] 노션/옵시디언에 학습 노트 폴더 생성
- [ ] 8주 캘린더 일정 입력 (매주 금요일 저녁 = 점검)
- [ ] 기존 leveldb-zns repo의 README 노후화 정도 점검 (Weekend 1에 작업 예정)

---

## 4. 주간 상세 로드맵

### Week 1 (Day 1-7): Foundation + Vertical Slice MVP

**목표**: Day 7까지 deposit → transfer → withdraw가 e2e로 동작 (모두 mock/단순)

#### Day 1 (월): EVM 기초 학습 + 프리미티브 부트스트랩 시작
**오전 (학습)**
- Mastering Ethereum Ch.13 (EVM) 정독
- EVM Yellow Paper §9 훑어보기
- Foundry book Ch.1-2 (forge init, forge test, cast)

**오후 (코딩)**
- `crates/common/`에 minimal Hash trait + keccak256 wrapper
- Transaction struct 정의 (단순화: Transfer만)
  ```rust
  pub struct Transaction {
      pub from: Address,
      pub to: Address,
      pub value: U256,
      pub nonce: u64,
      pub signature: Signature,
  }
  ```

**Deliverable**: `cargo test` 통과하는 common crate, hash + tx 단위 테스트

#### Day 2 (화): Minimal SMT (depth=8 시작)
- Depth 8짜리 minimal SMT 구현 (100줄 미만)
- 인터페이스: `insert`, `get`, `prove`, `verify`
- Empty subtree 최적화는 다음 주에
- 단위 테스트 5개 작성

**Deliverable**: 동작하는 minimal SMT, 단위 테스트 통과

#### Day 3 (수): Sequencer skeleton + RPC
- jsonrpsee로 JSON-RPC 서버
- `eth_sendTransaction` 흉내내는 RPC method 1개
- Mempool: `Arc<Mutex<Vec<Transaction>>>` (단순)
- HashMap<Address, Account> state (SMT 아직 X)

**Deliverable**: `cast send`로 RPC에 tx 보내면 mempool에 들어가는 것 확인

#### Day 4 (목): Stub L1 Contract + Anvil 통합
- Foundry로 minimal Inbox.sol 작성
  ```solidity
  contract Inbox {
      event BatchSubmitted(uint256 indexed id, bytes data);
      uint256 public nextBatchId;
      function submitBatch(bytes calldata data) external {
          emit BatchSubmitted(nextBatchId++, data);
      }
  }
  ```
- Anvil 띄우고 Sequencer가 batch를 raw bytes로 submit
- alloy-rs로 컨트랙트 호출

**Deliverable**: Anvil 로그에 BatchSubmitted 이벤트 확인 가능

#### Day 5 (금): Bridge Stub + Deposit/Withdraw 흐름
- minimal Bridge.sol 작성
  ```solidity
  contract Bridge {
      mapping(bytes32 => bool) public processed;
      event Deposit(address indexed user, uint256 amount);
      function deposit() external payable {
          emit Deposit(msg.sender, msg.value);
      }
      function withdraw(bytes32 id, address to, uint256 amount, bytes32[] calldata proof) external {
          // stub: 검증 없이 통과
          require(!processed[id], "processed");
          processed[id] = true;
          payable(to).transfer(amount);
      }
  }
  ```
- Sequencer가 Deposit 이벤트 watch → state에 반영
- 간단한 CLI: `l2-cli transfer <from> <to> <amount>`

**Deliverable**: 데모 시나리오 동작

#### Day 6 (토): E2E 통합 테스트 작성
- Bash 스크립트 또는 Rust 통합 테스트
  ```bash
  ./scripts/e2e_demo.sh
  # 1. anvil 실행
  # 2. contracts deploy
  # 3. sequencer 실행
  # 4. cast send으로 deposit 1 ETH
  # 5. l2-cli로 transfer
  # 6. cast send으로 withdraw
  # 7. balance 확인
  ```
- README에 Quick Start 섹션 작성

**Deliverable**: `./scripts/e2e_demo.sh` 한 방에 동작

#### Day 7 (일): Week 1 회고 + 블로그 1편 초안
- README에 아키텍처 다이어그램 추가 (excalidraw)
- 블로그 1편 초안: "EVM opcode 레벨에서 Uniswap V2 swap 한 번 추적해보기"
- Week 2 작업 항목 GitHub Issues 등록
- 금요일 점검 체크리스트 작성

**Week 1 최종 Deliverable**:
- E2E demo 동작 (모든 게 stub/단순)
- 블로그 1편 초안
- GitHub Actions CI 그린

---

### Week 2 (Day 8-14): Real Sparse Merkle Tree

**목표**: HashMap state → real SMT (depth 256), inclusion proof 생성/검증

#### 핵심 작업
- SMT depth 8 → 256으로 확장
- Empty subtree 최적화 (precomputed zero hashes h_0 ~ h_255)
- Inclusion proof 생성 (Merkle path)
- L1 Bridge에서 withdraw 시 SMT proof 검증 (Solidity로 verify 함수)

#### 수학 깊이 활용 포인트
- Why depth 256? Address space (160 bits) + collision-free positioning
- Why precomputed zeros? Storage O(2^256) → O(actual entries)
- Trade-off: SMT vs Patricia Trie (uniform proof size vs compact)

#### Solidity 측 작업
```solidity
library SMTVerifier {
    function verify(
        bytes32 root,
        bytes32 leaf,
        uint256 index,
        bytes32[256] memory proof
    ) internal pure returns (bool) {
        bytes32 current = leaf;
        for (uint256 i = 0; i < 256; i++) {
            if ((index >> i) & 1 == 0) {
                current = keccak256(abi.encodePacked(current, proof[i]));
            } else {
                current = keccak256(abi.encodePacked(proof[i], current));
            }
        }
        return current == root;
    }
}
```

#### Week 2 Deliverable
- Real SMT 구현 (depth 256)
- Solidity SMT verifier
- Withdraw가 진짜 proof 검증으로 동작
- 블로그 1편 완성 + 발행

---

### Week 3 (Day 15-21): Real L1 Contracts + State Commitment

**목표**: Stub 컨트랙트 → production-quality L1 컨트랙트 with challenge period

#### 핵심 작업
**Inbox.sol**
- Batch 데이터 calldata 저장
- Batch ID 시퀀스 관리

**StateCommitment.sol**
```solidity
contract StateCommitment {
    struct Commitment {
        bytes32 stateRoot;
        bytes32 batchHash;
        uint256 timestamp;
        bool finalized;
        address proposer;
    }
    Commitment[] public commitments;
    uint256 public constant CHALLENGE_PERIOD = 7 days;
    uint256 public constant BOND = 1 ether;

    mapping(address => uint256) public bonds;

    function commit(bytes32 stateRoot, bytes32 batchHash) external payable {
        require(msg.value == BOND, "bond required");
        bonds[msg.sender] += BOND;
        commitments.push(Commitment(stateRoot, batchHash, block.timestamp, false, msg.sender));
    }

    function finalize(uint256 id) external {
        Commitment storage c = commitments[id];
        require(!c.finalized, "finalized");
        require(block.timestamp >= c.timestamp + CHALLENGE_PERIOD, "in challenge");
        c.finalized = true;
        bonds[c.proposer] -= BOND;
        payable(c.proposer).transfer(BOND);
    }
}
```

**Bridge.sol 업데이트**
- Withdraw는 finalized commitment의 state root에 대해서만 가능
- Deposit은 L2 mempool에 자동 반영되도록 Sequencer가 watch

#### Foundry 테스트
- 95%+ 커버리지 목표
- `forge test --gas-report`로 가스 비용 추적
- `vm.warp`로 challenge period 시뮬레이션

#### Week 3 Deliverable
- 진짜 challenge period 동작
- Bond 시스템 동작
- Foundry test 95%+ 커버리지
- README에 컨트랙트 아키텍처 섹션 추가

---

### Week 4 (Day 22-28): Real STF + EVM 갭 메우기

**목표**: 직접 호출 STF → 진짜 transaction encoding/decoding + EVM 실전 학습

#### Rust 측 작업
- Transaction RLP encoding/decoding
- 서명 검증 (secp256k1, ecrecover와 호환)
- Block 구조: prev_state_root, tx_root, new_state_root, batch_id
- Replay protection (nonce 검증)

#### EVM 갭 메우기 (병행 학습)
- Day 22-23: `cast run --debug`로 mainnet tx trace 분석 (3개 이상)
  - Uniswap swap, Aave deposit, ERC-20 transfer
- Day 24-25: Reentrancy 취약 컨트랙트 작성 + 패치 (CEI 패턴)
- Day 26: Yul로 간단한 함수 작성 (assembly 친숙해지기)
- Day 27-28: Foundry advanced (fuzz testing, invariant testing)

#### Solidity 측 작업
- Inbox에 batch validation 추가 (signature, nonce 형식)
- `forge fuzz`로 fuzz 테스트 추가

#### Week 4 Deliverable
- Real STF 동작
- 1000개 random tx 처리 stress test 통과
- 블로그 2편 완성: "Foundry로 L1 Bridge 컨트랙트 작성 + 가스 최적화"
- EVM 학습 노트 정리

---

### Week 5 (Day 29-35): Fraud Proof Bisection Game

**목표**: 사용자가 작성한 "Data Availability and FraudProof" 보고서 내용을 실제 코드로

#### 핵심 작업
**Bisection Game 프로토콜**
```
1. Sequencer claims: "executing N steps from S_0 produces S_N"
2. Challenger disputes: "S_N is wrong"
3. Bisection rounds (log N):
   a. Sequencer reveals S_{N/2}
   b. Challenger picks left or right half
   c. Repeat until single step
4. One-step proof:
   a. Sequencer reveals (S_{k}, tx_k, S_{k+1})
   b. L1 contract executes single tx and verifies S_{k+1}
```

#### Mini-VM 명령어 정의
실제 EVM 실행 X. 우리만의 단순 명령어:
- TRANSFER(from, to, value)
- MINT(to, value)
- BURN(from, value)

#### Solidity 측 (DisputeGame.sol)
```solidity
contract DisputeGame {
    struct Game {
        address proposer;
        address challenger;
        uint256 batchId;
        uint256 stepLeft;
        uint256 stepRight;
        bytes32 stateLeft;
        bytes32 stateRight;
        uint256 lastMoveTime;
        bool finished;
    }
    function startChallenge(uint256 batchId) external payable;
    function bisect(uint256 gameId, bytes32 midState) external;
    function pickLeft(uint256 gameId) external;
    function pickRight(uint256 gameId) external;
    function oneStepProof(uint256 gameId, Tx calldata tx, bytes32[] calldata stateProof) external;
}
```

#### Rust Challenger 데몬
- 모든 batch를 자동 재실행
- State root mismatch 발견 시 자동 challenge 시작
- Bisection 자동 진행

#### Week 5 Deliverable
- 일부러 잘못된 batch 제출한 Sequencer를 Challenger가 자동으로 잡아내는 e2e 테스트
- Cannon README + Arbitrum BoLD 문서 정독 노트

---

### Week 6 (Day 36-42): Data Availability + 통합

**목표**: DA 처리 완성 + 전체 시스템 통합 + 데모 비디오 준비

#### DA 모드
**모드 A (필수)**: Calldata DA
- Batch 원본을 Inbox에 calldata로 저장
- Anyone can replay
- 단순하지만 가스 비쌈

**모드 B (스트레치)**: Blob DA 시뮬레이션
- EIP-4844 blob 형식 흉내
- Anvil의 4844 지원 활용

#### 운영 디테일
- L1 reorg 처리 (Sequencer 입장)
  - 어떤 깊이까지 reorg 처리할지 결정
  - 처리 못 하는 reorg 발생 시 panic + manual recovery
- Sequencer graceful shutdown (tokio cancellation)
- Withdraw e2e 시나리오 다듬기

#### 데모 비디오 준비
- 시나리오 스크립트 작성
- 화면 녹화 환경 준비 (OBS 또는 Loom)
- 한 번 리허설

#### Week 6 Deliverable
- 통합 시나리오 동작
- 데모 비디오 1차 (5분)
- README의 "How it works" 섹션 완성

---

### Week 7 (Day 43-49): 스트레치 — ZK Validity Proof

**선택지 A (강추): ZK Validity Proof**
- plonky3 또는 risc0 선택
- 단일 명령어 (TRANSFER 1개)에 대한 ZK 증명
- L1에 verifier 컨트랙트 배포
- "이 batch는 정직하다"를 0.5초 안에 증명 가능

**기술 깊이 노출 포인트**
- FRI/STARK 개념 (사용자 강점)
- Why plonky3 vs risc0?
  - plonky3: custom circuit, 빠르지만 작성 어려움
  - risc0: zkVM, 느리지만 일반 Rust 코드 증명 가능
- 단일 transfer 증명 회로 작성/사용

**선택지 B (안전): 성능 최적화**
- Sequencer TPS 측정
- SMT batch update 최적화 (sorted batch insertion)
- Criterion 벤치마크 + 그래프

#### Week 7 Deliverable
- 선택한 방향의 추가 기능 동작
- 블로그 3편 완성: "Optimistic vs ZK Rollup — 7일 윈도우는 어떻게 결정되며 ZK는 그걸 어떻게 0으로 만드나"

---

### Week 8 (Day 50-56): 패키징 & 마케팅

**목표**: 결과물을 "보이게" 만들기. 취업 시그널의 80%.

#### Day 50-51: README 마스터피스
**구조**
1. Hero (한 줄 + GIF)
2. Problem (왜 L2가 필요한가)
3. Architecture (다이어그램 + 컴포넌트 설명)
4. Quick Start (5분 안에 데모 돌릴 수 있게)
5. Deep Dive (각 컴포넌트의 "Why")
   - Sparse Merkle Tree (수학 깊이 노출)
   - Bisection Game (게임이론)
   - State Commitment (경제학)
   - ZK Validity Proof (옵셔널)
6. Benchmarks
7. What's Next
8. References

#### Day 52: 데모 비디오 최종본
- 시작 (30초): 문제 정의
- 아키텍처 (1분): 화면 다이어그램
- 라이브 데모 (2.5분): deposit → transfer → fraud proof → withdraw
- 기술 하이라이트 (1분): SMT 구현, ZK 스트레치
- 총 5분

#### Day 53-54: 블로그 시리즈 마무리
- 한글 3편 발행 (Velog 또는 Medium)
- 영문 1편 발행 (Mirror.xyz 또는 Medium)
- 블로그 시리즈 indexpage 작성

#### Day 55: SNS 노출
- 영문 트위터 스레드 (10트윗, GIF 첨부)
- 한국 디스코드/카톡방에 공유
- LinkedIn 업데이트

#### Day 56: 이력서/포트폴리오 + 지원
- 이력서 업데이트
- 5개 회사 cover letter 작성
- 동시 지원: DSRV, A41, Onther, Theori, 하이퍼리즘 + 글로벌 1-2곳

---

## 5. leveldb-zns 사이드 패키징 (별도 작업, 주말 2번)

### Weekend 1 (Week 4 끝나고)
**작업 내용**
- 기존 repo README portfolio-ready로 재작성
  - 한 줄 요약, 문제 정의, 접근, 결과 표, 핵심 코드 위치
  - 그래프 2-3개 (WAF, throughput before/after)
  - 아키텍처 다이어그램 (excalidraw)
- 한글 블로그 1편 (3000자)
  - 제목: "ZNS SSD 위에서 LevelDB 컴팩션을 다시 설계하다 — WAF 1.001 만들기"

### Weekend 2 (Week 8 끝나고)
**작업 내용**
- 영문 블로그 1편
  - 제목: "Rethinking LevelDB compaction on ZNS SSDs for blockchain state storage"
  - 마지막에 "...and this is why I'm building L2" 한 줄로 L2 프로젝트 연결
- 영문 트위터 스레드 1편 (5-7 트윗)

### 핵심 원칙
**새 작업 X. 이미 한 일을 글로 정리만.** L2 진행에 영향 X.

---

## 6. 블로그 시리즈 계획 (수학 깊이 박는 버전)

### 한글 시리즈 (3편)

**1편 (Week 1 발행)**: "EVM opcode 레벨에서 Uniswap V2 swap 한 번 추적해보기"
- Foundry cast로 mainnet trace 추출
- 각 opcode의 의미와 가스 분석
- 학습 측면: EVM 갭 메우는 과정의 외부화

**2편 (Week 4 발행)**: "Sparse Merkle Tree를 처음부터 만들기 — 왜 Patricia Trie 대신 SMT인가, 그리고 ZK와의 친화성"
- Empty subtree 최적화 수학적 설명
- Patricia vs SMT trade-off
- Future work: ZK 친화적 hash (Poseidon) 적용 가능성

**3편 (Week 7-8 발행)**: "Optimistic vs ZK Rollup — 7일 윈도우는 어떻게 결정되며 ZK는 그걸 어떻게 0으로 만드나"
- 게임이론적 안전성
- ZK validity proof의 의미
- 우리 Mini-Rollup의 ZK 스트레치 결과

### 영문 시리즈 (1편 + leveldb-zns 별도 1편)

**Mini-Rollup 종합편 (Week 8 발행)**: "Building an Optimistic Rollup from scratch in Rust + Solidity in 8 weeks"
- 전체 여정 + 결과물 + 회고
- GitHub 링크 + 데모 비디오 임베드

**leveldb-zns 별도편 (Weekend 2)**: "Rethinking LevelDB compaction on ZNS SSDs for blockchain state storage"

---

## 7. 회사별 지원 전략

### 주력 타겟 (한국)
| 회사 | 어필 포인트 | 우려 |
|---|---|---|
| **DSRV** | Validator/Infra 운영, leveldb-zns 깊이 | 글로벌 경쟁 치열 |
| **A41** | Validator + Restaking, EVM 이해 | 시니어 위주 |
| **Onther** | Tokamak L2, 한국 L2 회사 매칭 | 회사 규모 작음 |
| **Theori** | 보안 + 시스템 깊이 | 보안 회사라 L2 직접 매칭 약함 |
| **하이퍼리즘** | EVM + 트레이딩 인프라 | 주력은 트레이딩 |
| **HAECHI Labs** | 인프라 회사, 다양한 포지션 | 시니어 위주 |

### 글로벌 (Remote)
- Scroll, Taiko, Linea (zkEVM 팀들 — junior dev role)
- Reth contributor (Paradigm)
- Optimism Foundation (developer ecosystem)

### Cover Letter 한 줄 템플릿
```
"Rust로 Optimistic Rollup MVP 8주 구현 (Sequencer, Fraud Proof bisection game, 
L1 Bridge with 7-day challenge window). 별도로 ZNS SSD 위 LevelDB 컴팩션 
재설계 프로젝트로 WAF 1.001, throughput +23% 달성. ZK + GPU 시스템 깊이로 
Web3 인프라 분야에 기여하고 싶습니다."
```

---

## 8. 리스크 관리

### 위험 신호 & 대응

| 위험 | 시점 | 대응 |
|---|---|---|
| Day 7 e2e가 동작하지 않음 | Week 1 끝 | 스코프 더 줄이기 (transfer만, withdraw 다음 주) |
| Rust async 진도 안 빠짐 | Week 2 말 | tokio tutorial 1일 더, Sequencer 구조 단순화 |
| Solidity가 어려움 | Week 4 중간 | OpenZeppelin 컨트랙트 카피 후 수정으로 시작 |
| Bisection game 막힘 | Week 5 중간 | step depth 줄이기 (16 → 4), one-step만 구현 |
| ZK가 안 됨 | Week 7 | 선택지 B(성능 최적화)로 전환, 부끄러워 X |
| 갑자기 면접 잡힘 | 언제든 | vertical slice이므로 항상 데모 가능 |

### 시간이 부족할 때 자르는 우선순위
1. **자르지 말 것**: Sequencer + STF + L1 Inbox + Withdraw e2e + README
2. **먼저 자르기**: ZK 스트레치 → DA 모드 B → Fraud proof 자동화 → Challenger 데몬

---

## 9. 매주 검증 체크리스트 (금요일 저녁)

```
[ ] 이번 주 deliverable이 GitHub에 push됐다
[ ] CI (GitHub Actions)가 그린이다
[ ] README가 이번 주 추가분 반영했다
[ ] 한 가지는 블로그/노션에 글로 정리했다
[ ] 다음 주 작업 항목이 GitHub Issues에 등록됐다
[ ] e2e 데모가 여전히 동작한다 (vertical slice 원칙)
```

3개 다 N이면 **스코프 줄이기**.
2주 연속 못 채우면 **ZK 스트레치 포기**.

### 매일 자기 점검 (취침 전 1분)
```
오늘 commit이 있는가?
내일 첫 작업이 명확한가?
막혀 있는가? 막혀 있다면 누구에게 물어볼 수 있는가?
```

---

## 10. 학습 자료 링크

### EVM / Solidity
- Mastering Ethereum (Antonopoulos, Wood) — 무료 공개
- EVM Yellow Paper §9
- EVM Codes — https://www.evm.codes/
- Foundry Book — https://book.getfoundry.sh/
- Solidity by Example — https://solidity-by-example.org/

### Rollup / L2
- Vitalik의 "An Incomplete Guide to Rollups"
- Optimism Cannon README + 코드
- Arbitrum BoLD 논문 + 블로그
- L2Beat (실제 L2들의 비교)

### Sparse Merkle Tree
- Diem (Libra) JMT 코드
- Vitalik의 "Optimizing sparse Merkle trees"

### Rust 비동기
- Tokio Tutorial — https://tokio.rs/tokio/tutorial
- Rust Async Book

### ZK (Week 7 스트레치)
- plonky3 GitHub README
- risc0 starter templates
- "Why and How zk-SNARKs work" by Maksym Petkus

---

## 11. 결론 — 이 프로젝트가 끝났을 때 태주님 포지션

### 이력서 한 줄
> "Rust + Solidity로 Optimistic Rollup MVP를 8주에 구현. Fraud proof bisection game, Sparse Merkle Tree 상태 관리, Foundry 기반 L1 컨트랙트 + 7일 challenge window. (+ZK validity proof 스트레치). 추가로 ZNS SSD 위 LevelDB 컴팩션 재설계로 WAF 1.001 달성."

### 한국 블록체인 시장에서의 위치
- 학사 출신 중 "L2 직접 만들어본 사람"은 1년에 5명 안 나옴
- ZK + GPU 시스템 깊이까지 있는 사람은 거의 없음
- DSRV, A41, 하이퍼리즘, Onther, Theori 모두 서류 통과 가능
- 글로벌(remote) Scroll, Taiko, Linea junior 포지션도 도전 가능
- Reth contributor 트랙도 열림 (장기적)

### 시작 전 마지막 한 가지
**완벽함보다 완성을 추구하라.** 2개월 후의 80% 완성된 결과물이 6개월 후의 100% 완성된 결과물보다 훨씬 강합니다. 시장은 빠르게 움직이고, 채용 사이클도 짧습니다.

**오늘이 Day 0입니다. Day 1을 시작합시다.**

---

*문서 버전: 1.0*
*최초 작성: 2026-05-02*
*마지막 수정: 2026-05-02*
