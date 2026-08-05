<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>중3 과학 MBTI 32문항 실시간 진단 및 모둠 구성 시스템</title>
    <style>
        :root {
            --primary-color: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary-color: #475569;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --border-color: #e2e8f0;
            --text-main: #0f172a;
            --text-muted: #64748b;
            --accent-green: #10b981;
            --accent-orange: #f59e0b;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            padding: 20px;
            line-height: 1.5;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 24px;
            padding-bottom: 16px;
            border-bottom: 2px solid var(--border-color);
        }

        h1 {
            font-size: 1.8rem;
            color: var(--text-main);
            margin-bottom: 8px;
        }

        p.subtitle {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        .nav-tabs {
            display: flex;
            gap: 8px;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--border-color);
            background: #fff;
            padding: 8px 8px 0 8px;
            border-radius: 8px 8px 0 0;
        }

        .tab-btn {
            padding: 10px 20px;
            border: none;
            background: none;
            font-size: 1rem;
            font-weight: 600;
            color: var(--text-muted);
            cursor: pointer;
            border-bottom: 3px solid transparent;
            transition: all 0.2s;
        }

        .tab-btn.active {
            color: var(--primary-color);
            border-bottom-color: var(--primary-color);
        }

        .tab-content {
            display: none;
            background: var(--card-bg);
            padding: 24px;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }

        .tab-content.active {
            display: block;
        }

        .card {
            background: #fff;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 18px;
            margin-bottom: 16px;
        }

        .card-title {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 12px;
            color: var(--primary-dark);
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .option-label {
            display: flex;
            align-items: center;
            padding: 10px 14px;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .option-label:hover {
            background-color: #f1f5f9;
        }

        .option-label input {
            margin-right: 12px;
            width: 18px;
            height: 18px;
        }

        .form-group {
            margin-bottom: 16px;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 6px;
        }

        input[type="text"], input[type="number"], input[type="password"], select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            font-size: 0.95rem;
        }

        .btn-group {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            margin-top: 16px;
        }

        .btn {
            padding: 10px 16px;
            border: none;
            border-radius: 6px;
            font-size: 0.95rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .btn-primary { background: var(--primary-color); color: white; }
        .btn-primary:hover { background: var(--primary-dark); }
        
        .btn-secondary { background: var(--secondary-color); color: white; }
        .btn-secondary:hover { background: #334155; }

        .btn-green { background: var(--accent-green); color: white; }
        .btn-green:hover { background: #059669; }

        .btn-orange { background: var(--accent-orange); color: white; }
        .btn-orange:hover { background: #d97706; }

        .btn-outline { background: transparent; border: 1px solid var(--border-color); color: var(--text-main); }
        .btn-outline:hover { background: #f1f5f9; }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 12px;
            font-size: 0.9rem;
        }

        th, td {
            border: 1px solid var(--border-color);
            padding: 8px 12px;
            text-align: center;
        }

        th {
            background-color: #f1f5f9;
            font-weight: 600;
        }

        .group-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 16px;
            margin-top: 16px;
        }

        .group-card {
            border: 2px solid var(--primary-color);
            border-radius: 8px;
            padding: 12px;
            background: #fafafa;
        }

        .group-card h3 {
            font-size: 1.05rem;
            color: var(--primary-dark);
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 6px;
            margin-bottom: 8px;
            display: flex;
            justify-content: space-between;
        }

        .group-student-list {
            list-style: none;
        }

        .group-student-item {
            padding: 4px 0;
            display: flex;
            justify-content: space-between;
            font-size: 0.9rem;
            border-bottom: 1px dashed #e2e8f0;
        }

        .mbti-badge {
            background: #e0f2fe;
            color: #0369a1;
            padding: 2px 6px;
            border-radius: 4px;
            font-weight: 600;
            font-size: 0.8rem;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .modal-content {
            background: white;
            padding: 24px;
            border-radius: 8px;
            max-width: 400px;
            width: 90%;
        }

        .privacy-notice {
            background-color: #ecfdf5;
            border: 1px solid #a7f3d0;
            color: #065f46;
            padding: 10px 14px;
            border-radius: 6px;
            font-size: 0.85rem;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        @media print {
            body { background: white; padding: 0; }
            .nav-tabs, .btn-group, .privacy-notice, header p { display: none !important; }
            .container { max-width: 100%; }
            .tab-content { display: block !important; padding: 0; box-shadow: none; }
            .no-print { display: none !important; }
            .group-grid { grid-template-columns: repeat(2, 1fr); }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🧪 중3 과학 MBTI 32문항 실시간 진단 및 모둠 구성 System</h1>
        <p class="subtitle">Firebase 실시간 연동 — 학생 제출 데이터가 교사 화면에 즉시 자동 반영됩니다.</p>
    </header>

    <div class="privacy-notice">
        ⚡ <strong>실시간 연동 상태:</strong> 구글 Firebase 데이터베이스와 실시간 연결되어 있습니다.
    </div>

    <div class="nav-tabs">
        <button class="tab-btn active" id="btn-survey-tab">📝 학생 설문 응답 (32문항)</button>
        <button class="tab-btn" id="btn-admin-tab">🔒 교사 전용 관리자</button>
    </div>

    <!-- Tab 1: Student Survey -->
    <div id="survey-tab" class="tab-content active">
        <form id="surveyForm">
            <div class="card">
                <div class="card-title">학생 정보 입력</div>
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px;">
                    <div class="form-group">
                        <label for="studentNum">학번 (예: 30101)</label>
                        <input type="number" id="studentNum" required placeholder="5자리 학번 입력">
                    </div>
                    <div class="form-group">
                        <label for="studentName">이름</label>
                        <input type="text" id="studentName" required placeholder="이름 입력">
                    </div>
                </div>
            </div>

            <div id="questionsContainer"></div>

            <button type="submit" class="btn btn-primary" style="width: 100%; padding: 14px; font-size: 1.1rem; margin-top: 20px;">
                🚀 32문항 제출 및 실시간 전송하기
            </button>
        </form>

        <div id="surveySuccess" style="display: none; text-align: center; padding: 40px 20px;">
            <h2 style="color: var(--accent-green); margin-bottom: 12px;">✅ 응답이 성공적으로 제출되었습니다!</h2>
            <p style="color: var(--text-muted);">선생님 관리자 화면으로 결과가 즉시 전송되었습니다.</p>
            <button id="btnResetSurvey" class="btn btn-outline" style="margin-top: 20px;">다음 학생 입력하기</button>
        </div>
    </div>

    <!-- Tab 2: Teacher Management -->
    <div id="admin-tab" class="tab-content">
        <div class="card">
            <div class="card-title">🔑 교사 비밀번호 변경</div>
            <div style="display: flex; gap: 10px; align-items: flex-end; max-width: 500px;">
                <div class="form-group" style="flex: 1; margin-bottom: 0;">
                    <label for="newPassword">새 비밀번호 입력</label>
                    <input type="password" id="newPassword" placeholder="새 비밀번호">
                </div>
                <button id="btnChangePw" class="btn btn-primary">비밀번호 변경</button>
            </div>
        </div>

        <div class="card">
            <div class="card-title">📂 데이터 관리 및 내보내기</div>
            <div class="btn-group">
                <button id="btnLoadSample" class="btn btn-orange">⚡ 샘플 데이터 생성 (30명)</button>
                <button id="btnSaveFile" class="btn btn-green">💾 백업 파일 저장 (.json)</button>
                <button id="btnExportCSV" class="btn btn-outline">📊 CSV 엑셀 내보내기</button>
                <button id="btnClearAll" class="btn btn-outline" style="color: #ef4444;">🗑️ 전체 데이터 초기화</button>
            </div>
        </div>

        <div class="card">
            <div class="card-title">🧩 이질적 집단 자동 모둠 생성</div>
            <p style="font-size: 0.9rem; color: var(--text-muted); margin-bottom: 12px;">
                E/I, S/N, T/F, J/P 각 성향 점수를 반영하여 이질적 집단으로 8개 모둠을 자동 구성합니다.
            </p>
            <div class="btn-group">
                <button id="btnGenerateGroups" class="btn btn-primary">🎲 8개 모둠 자동 생성</button>
                <button onclick="window.print()" class="btn btn-secondary">🖨️ A4 인쇄 / PDF 저장</button>
            </div>
        </div>

        <div class="card">
            <div class="card-title">📋 실시간 수집된 학생 MBTI 명단 (<span id="studentCount">0</span>명)</div>
            <div style="max-height: 250px; overflow-y: auto;">
                <table>
                    <thead>
                        <tr>
                            <th>학번</th>
                            <th>이름</th>
                            <th>과학 MBTI</th>
                            <th>상세 점수 (E/I, S/N, T/F, J/P)</th>
                        </tr>
                    </thead>
                    <tbody id="studentTableBody">
                        <tr><td colspan="4">학생들이 제출하면 실시간으로 여기에 데이터가 나타납니다.</td></tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div class="card">
            <div class="card-title">👥 최종 구성된 모둠 결과</div>
            <div id="groupContainer" class="group-grid">
                <div style="grid-column: 1/-1; text-align: center; color: var(--text-muted); padding: 20px;">
                    '8개 모둠 자동 생성' 버튼을 누르면 이질 집단 모둠이 배치됩니다.
                </div>
            </div>
        </div>
    </div>
</div>

<div id="authModal" class="modal">
    <div class="modal-content">
        <h3 style="margin-bottom: 12px;">🔒 교사 인증</h3>
        <p style="font-size: 0.9rem; color: var(--text-muted); margin-bottom: 16px;">
            학생들의 MBTI 조회 및 관리자 모드 진입을 위한 비밀번호를 입력해주세요.<br>(초기 비밀번호: <strong id="currentPwHint">1234</strong>)
        </p>
        <input type="password" id="adminPassword" placeholder="비밀번호 입력" style="margin-bottom: 16px;">
        <div class="btn-group" style="justify-content: flex-end;">
            <button id="btnCloseAuth" class="btn btn-outline">취소</button>
            <button id="btnVerifyTeacher" class="btn btn-primary">확인</button>
        </div>
    </div>
</div>

<!-- Firebase SDK Module Script -->
<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
    import { getDatabase, ref, set, push, onValue, remove } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-database.js";

    // 1. Firebase Config Setup (선생님의 계정 키가 입력된 부분입니다)
    const firebaseConfig = {
      apiKey: "AIzaSyANutSXncmZfCSNdfcTMnsZG0uzTSsyNi4",
      authDomain: "science-mbti.firebaseapp.com",
      databaseURL: "https://science-mbti-default-rtdb.asia-southeast1.firebasedatabase.app",
      projectId: "science-mbti",
      storageBucket: "science-mbti.firebasestorage.app",
      messagingSenderId: "1007618356350",
      appId: "1:1007618356350:web:72951ebe16f92d41bc542f"
    };

    // Initialize Firebase & Database
    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);

    // State Variables
    let students = [];
    let isAuthenticated = false;
    let teacherPassword = localStorage.getItem('teacher_pw') || "1234";

    // 32 Questions (8 per dimension)
    const questions = [
        // E vs I (Q1 ~ Q8)
        { id: 1, dim: 'EI', title: "Q1. 과학 탐구 실습 시간에 나는?", a: "친구들과 끊임없이 말을 주고받으며 토론한다.", b: "혼자 조용히 관찰하고 결과를 정리한다.", valA: 'E', valB: 'I' },
        { id: 2, dim: 'EI', title: "Q2. 새로운 실험 기구를 다룰 때 나는?", a: "친구들에게 먼저 시범을 보이며 같이 써보자고 한다.", b: "설명서를 혼자 천천히 읽어본 뒤 시도한다.", valA: 'E', valB: 'I' },
        { id: 3, dim: 'EI', title: "Q3. 과학 수업 중 모둠 발표를 해야 할 때?", a: "발표자로 나서는 것에 별로 부담이 없다.", b: "발표보다는 자료 조사나 기록 역할을 선호한다.", valA: 'E', valB: 'I' },
        { id: 4, dim: 'EI', title: "Q4. 과학 탐구 중 모둠원이 막혔을 때 나는?", a: "즉시 의견을 내며 아이디어를 제안한다.", b: "머릿속으로 정리된 후에 차분하게 말한다.", valA: 'E', valB: 'I' },
        { id: 5, dim: 'EI', title: "Q5. 야외 과학 체험 학습에서 나의 모습은?", a: "친구들과 무리 지어 다니며 활발히 질문한다.", b: "관심 있는 전시물을 혼자 진지하게 관람한다.", valA: 'E', valB: 'I' },
        { id: 6, dim: 'EI', title: "Q6. 모둠 활동 에너지는 어디서 얻는가?", a: "친구들과 활발히 아이디어를 주고받을 때 힘이 난다.", b: "조용히 내 담당 역할을 완수할 때 편안하다.", valA: 'E', valB: 'I' },
        { id: 7, dim: 'EI', title: "Q7. 과학 퀴즈 골든벨 활동을 할 때?", a: "신나서 소리치며 모둠원과 소통한다.", b: "속으로 정답을 생각하며 침착하게 판을 든다.", valA: 'E', valB: 'I' },
        { id: 8, dim: 'EI', title: "Q8. 과학 실험 중 예상치 못한 현상이 생기면?", a: "주변 친구나 선생님에게 바로 말하고 시끌벅적 이야기한다.", b: "어디가 잘못되었는지 혼자 가만히 관찰해 본다.", valA: 'E', valB: 'I' },

        // S vs N (Q9 ~ Q16)
        { id: 9, dim: 'SN', title: "Q9. 과학 개념을 공부할 때 더 흥미로운 것은?", a: "눈에 보이는 실험 결과와 실제 수치 데이터", b: "그 원리가 우주나 미래 기술로 연결되는 상상", valA: 'S', valB: 'N' },
        { id: 10, dim: 'SN', title: "Q10. 교과서의 과학 원리를 읽을 때?", a: "명확하게 기술된 팩트와 정의를 먼저 파악한다.", b: "이 원리가 실제 현실 외에 다른 곳에도 쓰일까 상상한다.", valA: 'S', valB: 'N' },
        { id: 11, dim: 'SN', title: "Q11. 실험 보고서를 쓸 때 나의 스타일은?", a: "측정치, 그래프, 관찰 사실을 정확히 적는다.", b: "실험 결과가 의미하는 창의적 해석과 비유를 덧붙인다.", valA: 'S', valB: 'N' },
        { id: 12, dim: 'SN', title: "Q12. 과학 교구가 주어졌을 때 나는?", a: "정해진 안내서대로 완벽하게 작동시키는 데 집중한다.", b: "다른 응용 방법이나 변형 기법이 없는지 탐색한다.", valA: 'S', valB: 'N' },
        { id: 13, dim: 'SN', title: "Q13. 생물/지구과학 관찰 수업에서 끌리는 부분은?", a: "세포나 암석의 눈에 보이는 구체적인 구조", b: "생태계 생물들이 서로 미치는 거대한 원리와 관계", valA: 'S', valB: 'N' },
        { id: 14, dim: 'SN', title: "Q14. 과학교사 설명 중 기억에 잘 남는 것은?", a: "구체적인 사례와 현실적인 실험 결과 영상", b: "원리를 설명하기 위한 비유나 거대한 이론적 틀", valA: 'S', valB: 'N' },
        { id: 15, dim: 'SN', title: "Q15. 새로운 과학 기술 기사를 볼 때?", a: "현재 상용화된 기능과 실용성에 관심이 간다.", b: "미래 사회를 어떻게 바꿀지 가능성에 관심이 간다.", valA: 'S', valB: 'N' },
        { id: 16, dim: 'SN', title: "Q16. 물리/화학 공식을 대할 때?", a: "공식에 실제 숫자를 대입하여 정확한 값을 구한다.", b: "공식이 내포하고 있는 개념적 수식의 의미를 생각한다.", valA: 'S', valB: 'N' },

        // T vs F (Q17 ~ Q24)
        { id: 17, dim: 'TF', title: "Q17. 모둠 토의 중 누군가 잘못된 과학 원리를 말할 때?", a: "즉시 논리적 오류와 데이터 수치를 지적해 정정해 준다.", b: "상처받지 않게 말을 돌려 조심스럽게 기분을 살핀다.", valA: 'T', valB: 'F' },
        { id: 18, dim: 'TF', title: "Q18. 탐구 결과물 평가 시 가장 중요하게 생각하는 것은?", a: "실험 데이터의 정확성과 논리적 객관성", b: "모둠원 간의 협동심과 서로 간의 배려", valA: 'T', valB: 'F' },
        { id: 19, dim: 'TF', title: "Q19. 친구가 실험을 실수해서 망쳤을 때 반응은?", a: "어디서 실수가 발생했는지 원인을 분석해 준다.", b: "괜찮다고 위로하며 마음을 먼저 달래준다.", valA: 'T', valB: 'F' },
        { id: 20, dim: 'TF', title: "Q20. 모둠 내 역할 분담을 정할 때 기준은?", a: "각자의 능력과 효율성을 공정하게 따져 배치한다.", b: "모두가 희망하고 기분 좋은 방향으로 양보하며 결정한다.", valA: 'T', valB: 'F' },
        { id: 21, dim: 'TF', title: "Q21. 과학교사에게 칭찬받을 때 더 기분 좋은 말은?", a: "탐구 과정이 매우 논리적이고 정교하구나!", b: "모둠원과 협력하고 배려하는 모습이 참 예쁘구나!", valA: 'T', valB: 'F' },
        { id: 22, dim: 'TF', title: "Q22. 모둠원의 반대 의견에 설득되는 순간은?", a: "상대방의 데이터와 근거가 객관적일 때", b: "상대방이 절박하게 진심을 다해 호소할 때", valA: 'T', valB: 'F' },
        { id: 23, dim: 'TF', title: "Q23. 과학 탐구 과제 피드백을 들을 때 나는?", a: "비판적 지적이라도 객관적 사실이면 담담히 수용한다.", b: "지적받으면 약간 서운하거나 기분이 신경 쓰인다.", valA: 'T', valB: 'F' },
        { id: 24, dim: 'TF', title: "Q24. 모둠 내 갈등이 생겼을 때 나의 해결 방식은?", a: "옳고 그름을 명확히 따져 원칙대로 해결한다.", b: "서로 대화로 풀며 원만한 관계를 회복시킨다.", valA: 'T', valB: 'F' },

        // J vs P (Q25 ~ Q32)
        { id: 25, dim: 'JP', title: "Q25. 과학 실험 계획을 세울 때 나의 행동은?", a: "시작 전 준비물, 시간 배분, 순서를 미리 정한다.", b: "일단 실험을 시작하고 상황에 맞춰 순발력 있게 진행한다.", valA: 'J', valB: 'P' },
        { id: 26, dim: 'JP', title: "Q26. 탐구 보고서 제출 기한이 정해졌을 때?", a: "미리 며칠 전부터 분량을 나누어 계획적으로 완성한다.", b: "마감 직전에 집중력을 발휘하여 신속하게 제출한다.", valA: 'J', valB: 'P' },
        { id: 27, dim: 'JP', title: "Q27. 나의 과학 노트나 필기 상태는?", a: "단원별, 색깔별로 체계적이고 깔끔하게 정리되어 있다.", b: "자유롭게 적혀 있어 필요한 부분만 찾아보는 편이다.", valA: 'J', valB: 'P' },
        { id: 28, dim: 'JP', title: "Q28. 실험 중 예상치 못한 변수가 생기면?", a: "계획이 틀어져 불편함을 느끼고 재조정을 시도한다.", b: "오히려 새로운 변수가 흥미롭고 유연하게 대응한다.", valA: 'J', valB: 'P' },
        { id: 29, dim: 'JP', title: "Q29. 모둠 준비물을 챙길 때 나는?", a: "미리 체크리스트를 만들어 하나씩 확인 후 챙긴다.", b: "수업 직전에 생각나는 대로 수습하여 준비한다.", valA: 'J', valB: 'P' },
        { id: 30, dim: 'JP', title: "Q30. 과학 탐구 프로젝트를 진행할 때?", a: "단계별 진행 상황을 체크하며 순서대로 나아간다.", b: "여러 아이디어를 자유롭게 오가며 융통성 있게 수행한다.", valA: 'J', valB: 'P' },
        { id: 31, dim: 'JP', title: "Q31. 실험실 정리정돈 시 나의 행동은?", a: "사용한 시약과 기구를 제자리에 정확하게 정리한다.", b: "대강 수합해 두고 빠르게 마무리하는 편이다.", valA: 'J', valB: 'P' },
        { id: 32, dim: 'JP', title: "Q32. 과학 수업 시간에 더 편안함을 느끼는 환경은?", a: "수업 목표와 과정이 명확하게 정해진 체계적인 수업", b: "학생 자율성이 보장되고 형식이 자유로운 수업", valA: 'J', valB: 'P' }
    ];

    // Render Questions
    function renderQuestions() {
        const container = document.getElementById('questionsContainer');
        container.innerHTML = questions.map(q => `
            <div class="card">
                <div class="card-title">${q.title}</div>
                <div class="options">
                    <label class="option-label">
                        <input type="radio" name="q${q.id}" value="${q.valA}" required>
                        ${q.a}
                    </label>
                    <label class="option-label">
                        <input type="radio" name="q${q.id}" value="${q.valB}">
                        ${q.b}
                    </label>
                </div>
            </div>
        `).join('');
    }
    renderQuestions();

    // Firebase Realtime Sync (Listen for Student Data)
    const studentsRef = ref(db, 'students');
    onValue(studentsRef, (snapshot) => {
        const data = snapshot.val();
        if (data) {
            students = Object.values(data);
        } else {
            students = [];
        }
        updateStudentTable();
    });

    // Event Handlers & Tab Switch
    function switchTab(tabId) {
        if (tabId === 'admin-tab' && !isAuthenticated) {
            openTeacherAuth();
            return;
        }
        document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
        document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
        
        if(tabId === 'survey-tab') document.getElementById('btn-survey-tab').classList.add('active');
        if(tabId === 'admin-tab') document.getElementById('btn-admin-tab').classList.add('active');
        
        document.getElementById(tabId).classList.add('active');
    }

    function openTeacherAuth() {
        if (isAuthenticated) {
            switchTab('admin-tab');
        } else {
            document.getElementById('currentPwHint').innerText = teacherPassword === "1234" ? "1234" : "기존 변경된 비밀번호";
            document.getElementById('authModal').style.display = 'flex';
        }
    }

    document.getElementById('btn-survey-tab').onclick = () => switchTab('survey-tab');
    document.getElementById('btn-admin-tab').onclick = () => openTeacherAuth();
    document.getElementById('btnCloseAuth').onclick = () => document.getElementById('authModal').style.display = 'none';

    document.getElementById('btnVerifyTeacher').onclick = () => {
        const pw = document.getElementById('adminPassword').value;
        if (pw === teacherPassword) {
            isAuthenticated = true;
            document.getElementById('authModal').style.display = 'none';
            switchTab('admin-tab');
        } else {
            alert("비밀번호가 일치하지 않습니다.");
        }
    };

    document.getElementById('btnChangePw').onclick = () => {
        const newPw = document.getElementById('newPassword').value;
        if (!newPw) {
            alert("새 비밀번호를 입력해주세요.");
            return;
        }
        teacherPassword = newPw;
        localStorage.setItem('teacher_pw', newPw);
        alert("교사 비밀번호가 성공적으로 변경되었습니다.");
        document.getElementById('newPassword').value = '';
    };

    // Form Submit (Push to Firebase)
    document.getElementById('surveyForm').onsubmit = (e) => {
        e.preventDefault();
        const num = document.getElementById('studentNum').value;
        const name = document.getElementById('studentName').value;
        
        let score = { E:0, I:0, S:0, N:0, T:0, F:0, J:0, P:0 };

        questions.forEach(q => {
            const selected = document.querySelector(`input[name="q${q.id}"]:checked`).value;
            score[selected]++;
        });

        const mbti = (score.E >= score.I ? 'E' : 'I') +
                     (score.S >= score.N ? 'S' : 'N') +
                     (score.T >= score.F ? 'T' : 'F') +
                     (score.J >= score.P ? 'J' : 'P');

        const detail = `E${score.E}I${score.I}/S${score.S}N${score.N}/T${score.T}F${score.F}/J${score.J}P${score.P}`;

        // Save student data using 학번 as key in Firebase
        set(ref(db, 'students/' + num), { num, name, mbti, detail });

        document.getElementById('surveyForm').style.display = 'none';
        document.getElementById('surveySuccess').style.display = 'block';
    };

    document.getElementById('btnResetSurvey').onclick = () => {
        document.getElementById('surveyForm').reset();
        document.getElementById('surveyForm').style.display = 'block';
        document.getElementById('surveySuccess').style.display = 'none';
    };

    function updateStudentTable() {
        document.getElementById('studentCount').innerText = students.length;
        const tbody = document.getElementById('studentTableBody');
        
        if (students.length === 0) {
            tbody.innerHTML = `<tr><td colspan="4">학생들이 제출하면 실시간으로 여기에 데이터가 나타납니다.</td></tr>`;
            return;
        }

        tbody.innerHTML = students.map(s => `
            <tr>
                <td>${s.num}</td>
                <td>${s.name}</td>
                <td><span class="mbti-badge">${s.mbti}</span></td>
                <td style="font-size:0.85rem; color:var(--text-muted);">${s.detail || '기본 입력'}</td>
            </tr>
        `).join('');
    }

    // Admin Tools
    document.getElementById('btnLoadSample').onclick = () => {
        const types = ["ESTJ", "INFP", "ENTP", "ISFJ", "ESFP", "INTJ", "ENFJ", "ISTP"];
        for (let i = 1; i <= 30; i++) {
            const num = 30100 + i;
            const name = `학생${i}`;
            const mbti = types[i % 8];
            set(ref(db, 'students/' + num), {
                num: num,
                name: name,
                mbti: mbti,
                detail: `샘플 데이터 (${mbti})`
            });
        }
        alert("30명의 샘플 데이터가 Firebase로 실시간 생성되었습니다.");
    };

    document.getElementById('btnClearAll').onclick = () => {
        if(confirm("Firebase에 저장된 모든 학생 데이터가 삭제됩니다. 계속하시겠습니까?")) {
            remove(ref(db, 'students'));
            document.getElementById('groupContainer').innerHTML = `<div style="grid-column: 1/-1; text-align: center; color: var(--text-muted); padding: 20px;">'8개 모둠 자동 생성' 버튼을 누르면 이질 집단 모둠이 배치됩니다.</div>`;
        }
    };

    document.getElementById('btnGenerateGroups').onclick = () => {
        if (students.length === 0) {
            alert("모둠을 구성할 학생 데이터가 없습니다.");
            return;
        }

        const shuffled = [...students].sort(() => Math.random() - 0.5);
        shuffled.sort((a, b) => a.mbti.localeCompare(b.mbti));

        const groupCount = 8;
        const groups = Array.from({ length: groupCount }, () => []);

        shuffled.forEach((student, index) => {
            const groupIdx = index % groupCount;
            groups[groupIdx].push(student);
        });

        const container = document.getElementById('groupContainer');
        container.innerHTML = groups.map((grp, idx) => `
            <div class="group-card">
                <h3>모둠 ${idx + 1} <span style="font-size:0.85rem; color:var(--text-muted); font-weight:normal;">(${grp.length}명)</span></h3>
                <ul class="group-student-list">
                    ${grp.map(s => `
                        <li class="group-student-item">
                            <span><strong>${s.name}</strong> (${s.num})</span>
                            <span class="mbti-badge">${s.mbti}</span>
                        </li>
                    `).join('')}
                </ul>
            </div>
        `).join('');
    };

    document.getElementById('btnSaveFile').onclick = () => {
        const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(students, null, 2));
        const downloadAnchor = document.createElement('a');
        downloadAnchor.setAttribute("href", dataStr);
        downloadAnchor.setAttribute("download", `과학_MBTI_32문항_데이터_${new Date().toISOString().slice(0,10)}.json`);
        document.body.appendChild(downloadAnchor);
        downloadAnchor.click();
        downloadAnchor.remove();
    };

    document.getElementById('btnExportCSV').onclick = () => {
        if (students.length === 0) {
            alert("내보낼 데이터가 없습니다.");
            return;
        }
        let csvContent = "data:text/csv;charset=utf-8,\uFEFF학번,이름,과학MBTI,상세점수\n";
        students.forEach(s => {
            csvContent += `${s.num},${s.name},${s.mbti},${s.detail || ''}\n`;
        });
        const encodedUri = encodeURI(csvContent);
        const link = document.createElement("a");
        link.setAttribute("href", encodedUri);
        link.setAttribute("download", `과학_MBTI_결과_${new Date().toISOString().slice(0,10)}.csv`);
        document.body.appendChild(link);
        link.click();
        link.remove();
    };
</script>

</body>
</html>
