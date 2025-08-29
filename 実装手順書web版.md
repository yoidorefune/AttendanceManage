# 出席管理システム Web版 実装手順書

## 📋 **開発全体スケジュール**

| フェーズ | 期間 | 主な作業内容 | 成果物 |
|---------|------|--------------|--------|
| Phase 1 | 1週間 | プロジェクト初期設定 | Firebase設定、開発環境構築 |
| Phase 2 | 2週間 | 詳細設計書作成 | システム・DB・API・コンポーネント設計 |
| Phase 3 | 2週間 | UIデザイン・ワイヤーフレーム | デザインシステム、画面設計 |
| Phase 4 | 1週間 | データベース設計詳細化 | セキュリティルール、最適化設計 |
| Phase 5 | 2週間 | プロトタイプ開発 | 認証機能、基本CRUD |
| Phase 6 | 8週間 | 段階的コーディング | 全機能実装 |
| Phase 7 | 3週間 | テスト・デプロイ準備 | テスト、本番環境 |
| **合計** | **19週間** | **約4.5ヶ月** | **完全なWebシステム** |

---

## 🚀 **Phase 1: プロジェクト初期設定（1週間）**

### **1.1. Firebase プロジェクト作成・設定**

#### **Day 1: Firebase プロジェクト作成**
```bash
# 1. Firebase Console でプロジェクト作成
https://console.firebase.google.com/

# 2. Firebase CLI インストール
npm install -g firebase-tools

# 3. Firebase ログイン
firebase login

# 4. プロジェクト初期化
firebase init
```

#### **有効化するサービス**
- ✅ Authentication (Email/Password)
- ✅ Firestore Database
- ✅ Storage
- ✅ Hosting
- ✅ Functions

#### **Day 2: React プロジェクト作成**
```bash
# Vite + React + TypeScript プロジェクト作成
npm create vite@latest attendance-system-web -- --template react-ts

# 依存関係インストール
cd attendance-system-web
npm install

# Firebase SDK インストール
npm install firebase

# React関連パッケージ
npm install react-router-dom @tanstack/react-query zustand

# Ant Design
npm install antd @ant-design/icons

# Firebase Hooks
npm install react-firebase-hooks

# 開発用ツール
npm install -D eslint prettier @typescript-eslint/eslint-plugin
```

#### **Day 3: プロジェクト構成作成**
```
src/
├── components/          # 共通コンポーネント
│   ├── layout/         # レイアウト関連
│   ├── forms/          # フォーム関連
│   └── ui/             # UI基本コンポーネント
├── pages/              # ページコンポーネント
│   ├── auth/           # 認証関連
│   ├── teacher/        # 教職員向けページ
│   └── student/        # 学生向けページ
├── hooks/              # カスタムフック
├── services/           # Firebase関連サービス
├── store/              # Zustand ストア
├── types/              # TypeScript型定義
├── utils/              # ユーティリティ関数
└── constants/          # 定数
```

#### **Day 4-5: 基本認証機能実装**
```typescript
// services/auth.ts
import { auth } from './firebase';
import { signInWithEmailAndPassword, createUserWithEmailAndPassword } from 'firebase/auth';

// types/user.ts
export interface User {
  uid: string;
  email: string;
  userType: 'teacher' | 'student';
  studentId?: string;
}

// hooks/useAuth.ts
import { useAuthState } from 'react-firebase-hooks/auth';
```

#### **成果物**
- ✅ Firebase プロジェクト設定完了
- ✅ React + TypeScript 開発環境構築
- ✅ 基本的な認証機能実装
- ✅ プロジェクト構造確立

---

## 📊 **Phase 2: 詳細設計書作成（2週間）**

### **2.1. システムアーキテクチャ設計（Week 1）**

#### **Day 1-2: システム全体設計**
**作成ファイル**: `docs/system-architecture.md`
- コンポーネント図
- データフロー図
- セキュリティアーキテクチャ
- 通信プロトコル設計

#### **Day 3-4: API設計書作成**
**作成ファイル**: `docs/api-specification.md`
```typescript
// Firebase Functions API設計例
interface AttendanceAPI {
  // CSVインポート
  importCSV: (file: File, type: 'students' | 'schedule' | 'attendance') => Promise<ImportResult>;
  
  // データエクスポート
  exportAttendanceData: (params: ExportParams) => Promise<string>;
  
  // 出席データ一括更新
  bulkUpdateAttendance: (records: AttendanceRecord[]) => Promise<UpdateResult>;
}
```

#### **Day 5: 状態管理設計**
**作成ファイル**: `docs/state-management.md`
```typescript
// Zustand Store 設計
interface AppState {
  user: User | null;
  students: Student[];
  attendanceData: AttendanceRecord[];
  filters: FilterState;
  ui: UIState;
}
```

### **2.2. データベース・コンポーネント設計（Week 2）**

#### **Day 1-2: Firestore スキーマ詳細化**
**作成ファイル**: `docs/database-schema.md`
```javascript
// Firestore コレクション詳細設計
{
  "users": {
    "structure": {
      "uid": "string",
      "email": "string", 
      "userType": "teacher | student",
      "profile": {
        "name": "string",
        "studentId": "string | null",
        "grade": "number | null",
        "course": "string | null"
      },
      "settings": {
        "theme": "light | dark",
        "notifications": "boolean"
      },
      "timestamps": {
        "createdAt": "timestamp",
        "updatedAt": "timestamp",
        "lastLogin": "timestamp"
      }
    },
    "indexes": [
      {"field": "userType"},
      {"field": "profile.studentId"}
    ]
  }
}
```

#### **Day 3-4: コンポーネント設計**
**作成ファイル**: `docs/component-specification.md`
```typescript
// 主要コンポーネント設計
interface ComponentSpecs {
  AttendanceTable: {
    props: AttendanceTableProps;
    state: AttendanceTableState;
    methods: AttendanceTableMethods;
  };
  
  StudentDashboard: {
    layout: 'grid' | 'list';
    widgets: ['summary', 'calendar', 'statistics'];
  };
  
  CSVImporter: {
    supportedTypes: ['text/csv'];
    validationRules: ValidationRule[];
    progressTracking: boolean;
  };
}
```

#### **Day 5: セキュリティ・パフォーマンス設計**
**作成ファイル**: `docs/security-performance.md`
- Firestore セキュリティルール詳細
- クエリ最適化戦略
- キャッシュ戦略

#### **成果物**
- ✅ システムアーキテクチャ設計書
- ✅ API仕様書
- ✅ データベーススキーマ詳細
- ✅ コンポーネント設計書
- ✅ セキュリティ・パフォーマンス設計書

---

## 🎨 **Phase 3: UIデザイン・ワイヤーフレーム（2週間）**

### **3.1. ユーザーエクスペリエンス設計（Week 1）**

#### **Day 1-2: ユーザーフロー作成**
**作成ファイル**: `docs/user-flow.md`
```mermaid
graph TD
    A[ログイン] --> B{ユーザータイプ}
    B -->|教職員| C[教職員ダッシュボード]
    B -->|学生| D[学生ダッシュボード]
    C --> E[月次集計表]
    C --> F[年間集計表]
    C --> G[データ管理]
```

#### **Day 3-4: ワイヤーフレーム作成**
**作成ファイル**: `docs/wireframes/`
- `login.png` - ログイン画面
- `teacher-dashboard.png` - 教職員ダッシュボード
- `student-dashboard.png` - 学生ダッシュボード
- `attendance-table.png` - 出席管理テーブル
- `mobile-layouts.png` - モバイル対応レイアウト

#### **Day 5: アクセシビリティ設計**
**作成ファイル**: `docs/accessibility.md`
- カラーコントラスト基準
- キーボードナビゲーション
- スクリーンリーダー対応

### **3.2. デザインシステム構築（Week 2）**

#### **Day 1-2: デザインシステム定義**
**作成ファイル**: `src/styles/design-system.ts`
```typescript
export const theme = {
  colors: {
    primary: '#1890ff',
    success: '#52c41a',
    warning: '#faad14',
    error: '#f5222d',
    text: '#262626',
    background: '#ffffff'
  },
  spacing: {
    xs: 4, sm: 8, md: 16, lg: 24, xl: 32
  },
  breakpoints: {
    mobile: '768px',
    tablet: '1024px',
    desktop: '1200px'
  }
};
```

#### **Day 3-4: レスポンシブ対応設計**
**作成ファイル**: `docs/responsive-design.md`
- モバイルファースト戦略
- ブレークポイント定義
- タッチ操作最適化

#### **Day 5: UIコンポーネント仕様**
**作成ファイル**: `docs/ui-components.md`
```typescript
// 共通UIコンポーネント仕様
interface UIComponents {
  DataTable: {
    features: ['sorting', 'filtering', 'pagination', 'export'];
    responsive: true;
    accessibility: 'WCAG 2.1 AA';
  };
  
  FormComponents: {
    validation: 'real-time';
    errorDisplay: 'inline + summary';
    autoSave: 'configurable';
  };
}
```

#### **成果物**
- ✅ ユーザーフロー図
- ✅ 全画面ワイヤーフレーム
- ✅ デザインシステム定義
- ✅ レスポンシブ設計書
- ✅ アクセシビリティ対応書

---

## 🗄️ **Phase 4: データベース設計詳細化（1週間）**

### **4.1. Firestore 最適化設計（Day 1-3）**

#### **セキュリティルール作成**
**作成ファイル**: `firestore.rules`
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // ユーザーは自分のデータのみアクセス可能
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // 学生は自分の出席データのみ閲覧可能
    match /attendance_records/{recordId} {
      allow read: if request.auth != null && 
        (resource.data.studentId == getUserStudentId(request.auth.uid) || 
         getUserType(request.auth.uid) == 'teacher');
      allow write: if request.auth != null && getUserType(request.auth.uid) == 'teacher';
    }
    
    // 教職員のみ学生データにアクセス可能
    match /students/{studentId} {
      allow read: if request.auth != null && getUserType(request.auth.uid) == 'teacher';
      allow write: if request.auth != null && getUserType(request.auth.uid) == 'teacher';
    }
  }
}
```

#### **インデックス設計**
**作成ファイル**: `firestore.indexes.json`
```json
{
  "indexes": [
    {
      "collectionGroup": "attendance_records",
      "queryScope": "COLLECTION",
      "fields": [
        {"fieldPath": "studentId", "order": "ASCENDING"},
        {"fieldPath": "date", "order": "ASCENDING"}
      ]
    },
    {
      "collectionGroup": "students", 
      "queryScope": "COLLECTION",
      "fields": [
        {"fieldPath": "grade", "order": "ASCENDING"},
        {"fieldPath": "course", "order": "ASCENDING"}
      ]
    }
  ]
}
```

### **4.2. データマイグレーション戦略（Day 4-5）**

#### **CSV インポート処理設計**
**作成ファイル**: `docs/data-migration.md`
```typescript
// CSV インポート処理フロー
interface ImportProcess {
  validation: {
    fileFormat: 'CSV validation';
    encoding: 'Shift-JIS detection';
    headers: 'Column mapping';
    dataTypes: 'Type validation';
  };
  
  processing: {
    batchSize: 500; // Firestore 書き込み制限対応
    errorHandling: 'Partial success support';
    rollback: 'Transaction support';
  };
  
  monitoring: {
    progress: 'Real-time progress tracking';
    logging: 'Import history management';
  };
}
```

#### **パフォーマンス最適化**
**作成ファイル**: `docs/performance-optimization.md`
- クエリ最適化戦略
- キャッシュ戦略
- バッチ処理設計

#### **成果物**
- ✅ Firestore セキュリティルール
- ✅ データベースインデックス設計
- ✅ データマイグレーション戦略
- ✅ パフォーマンス最適化設計

---

## 🛠️ **Phase 5: プロトタイプ開発（2週間）**

### **5.1. 認証機能実装（Week 1）**

#### **Day 1-2: Firebase Authentication 実装**
```typescript
// services/auth.ts の完全実装
export class AuthService {
  async signIn(email: string, password: string): Promise<User> {
    const userCredential = await signInWithEmailAndPassword(auth, email, password);
    const userDoc = await this.getUserProfile(userCredential.user.uid);
    return { ...userCredential.user, ...userDoc };
  }
  
  async signUp(email: string, password: string, profile: UserProfile): Promise<User> {
    const userCredential = await createUserWithEmailAndPassword(auth, email, password);
    await this.createUserProfile(userCredential.user.uid, profile);
    return userCredential.user;
  }
}
```

#### **Day 3-4: ユーザータイプ別ダッシュボード**
```typescript
// pages/Dashboard.tsx
const Dashboard: React.FC = () => {
  const { user } = useAuth();
  
  if (user?.userType === 'teacher') {
    return <TeacherDashboard />;
  } else if (user?.userType === 'student') {
    return <StudentDashboard />;
  }
  
  return <div>ユーザータイプが不明です</div>;
};
```

#### **Day 5: 基本ルーティング実装**
```typescript
// App.tsx
const AppRouter: React.FC = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/dashboard" element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
        <Route path="/attendance" element={<ProtectedRoute><AttendanceTable /></ProtectedRoute>} />
      </Routes>
    </BrowserRouter>
  );
};
```

### **5.2. 基本CRUD機能実装（Week 2）**

#### **Day 1-3: 学生データ管理**
```typescript
// services/studentService.ts
export class StudentService {
  async getStudents(filters: StudentFilter): Promise<Student[]> {
    let query = collection(db, 'students');
    
    if (filters.grade) {
      query = query.where('grade', '==', filters.grade);
    }
    
    const snapshot = await getDocs(query);
    return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  }
  
  async updateStudent(id: string, data: Partial<Student>): Promise<void> {
    await updateDoc(doc(db, 'students', id), data);
  }
}
```

#### **Day 4-5: 出席データ基本表示**
```typescript
// components/AttendanceTable.tsx
const AttendanceTable: React.FC = () => {
  const { data: students } = useQuery(['students'], () => studentService.getStudents({}));
  const { data: attendanceRecords } = useQuery(['attendance'], () => attendanceService.getRecords({}));
  
  return (
    <Table
      dataSource={students}
      columns={getAttendanceColumns(attendanceRecords)}
      pagination={{ pageSize: 50 }}
    />
  );
};
```

#### **成果物**
- ✅ 完全な認証システム
- ✅ ユーザータイプ別ダッシュボード
- ✅ 基本的なCRUD機能
- ✅ Firebase接続確認済み
- ✅ UI基本コンポーネント

---

## 💻 **Phase 6: 段階的コーディング（8週間）**

### **6.1. Week 1-2: 認証・基本UI強化**

#### **認証機能完全版**
- パスワードリセット機能
- メール認証
- セッション管理
- 自動ログアウト

#### **基本UI コンポーネント**
- レイアウトコンポーネント
- ナビゲーション
- ローディング・エラー表示
- 通知システム

### **6.2. Week 3-4: データ管理機能**

#### **CSV インポート機能**
```typescript
// components/CSVImporter.tsx
const CSVImporter: React.FC<CSVImporterProps> = ({ type }) => {
  const [uploading, setUploading] = useState(false);
  const [progress, setProgress] = useState(0);
  
  const handleUpload = async (file: File) => {
    setUploading(true);
    try {
      const result = await csvImportService.importFile(file, type, {
        onProgress: setProgress
      });
      message.success(`${result.successCount}件のデータをインポートしました`);
    } catch (error) {
      message.error('インポートに失敗しました');
    } finally {
      setUploading(false);
    }
  };
  
  return <Upload.Dragger onDrop={handleUpload} />;
};
```

#### **学生データ管理**
- 学生情報CRUD
- 一括編集機能
- データバリデーション

### **6.3. Week 5-6: 出席管理機能**

#### **月次集計表**
```typescript
// components/MonthlyAttendanceTable.tsx
const MonthlyAttendanceTable: React.FC = () => {
  const [selectedMonth, setSelectedMonth] = useState(dayjs());
  const [filters, setFilters] = useState<AttendanceFilter>({});
  
  const { data, isLoading } = useQuery(
    ['attendance', selectedMonth, filters],
    () => attendanceService.getMonthlyData(selectedMonth, filters)
  );
  
  const handleStatusChange = async (studentId: string, date: string, status: AttendanceStatus) => {
    await attendanceMutation.mutateAsync({
      studentId,
      date, 
      status,
      modifiedBy: user.uid
    });
  };
  
  return (
    <div>
      <AttendanceFilters onChange={setFilters} />
      <MonthSelector value={selectedMonth} onChange={setSelectedMonth} />
      <EditableTable 
        data={data}
        onStatusChange={handleStatusChange}
        loading={isLoading}
      />
    </div>
  );
};
```

#### **リアルタイム同期**
```typescript
// hooks/useRealTimeAttendance.ts
export const useRealTimeAttendance = (filters: AttendanceFilter) => {
  const [data, setData] = useState<AttendanceRecord[]>([]);
  
  useEffect(() => {
    const unsubscribe = onSnapshot(
      query(collection(db, 'attendance_records'), ...buildFilters(filters)),
      (snapshot) => {
        const updates = snapshot.docChanges().map(change => ({
          type: change.type,
          data: { id: change.doc.id, ...change.doc.data() }
        }));
        
        setData(prevData => applyUpdates(prevData, updates));
      }
    );
    
    return unsubscribe;
  }, [filters]);
  
  return data;
};
```

### **6.4. Week 7-8: 集計・エクスポート機能**

#### **年間集計表**
```typescript
// components/AnnualSummaryTable.tsx
const AnnualSummaryTable: React.FC = () => {
  const { data: summaryData } = useQuery(
    ['annual-summary', filters],
    () => attendanceService.getAnnualSummary(filters)
  );
  
  const calculateRemainingAbsences = (student: Student, currentData: AttendanceData) => {
    const totalRequiredDays = student.totalRequiredDays;
    const requiredAttendanceDays = totalRequiredDays * 0.9;
    const currentAttendanceDays = currentData.attendanceDays;
    const remainingRequiredDays = totalRequiredDays - currentData.processedDays;
    
    return Math.max(0, remainingRequiredDays - (requiredAttendanceDays - currentAttendanceDays));
  };
  
  return (
    <Table
      dataSource={summaryData}
      columns={[
        ...studentInfoColumns,
        ...monthlyColumns,
        {
          title: '残り欠席許容日数',
          render: (_, student) => calculateRemainingAbsences(student, student.attendanceData)
        }
      ]}
    />
  );
};
```

#### **CSV エクスポート機能**
```typescript
// services/exportService.ts
export class ExportService {
  async exportAttendanceData(params: ExportParams): Promise<string> {
    const data = await attendanceService.getFilteredData(params);
    
    const csvContent = data.map(record => [
      record.studentId,
      record.name,
      record.grade,
      record.course,
      ...record.monthlyData.map(month => month.attendanceRate)
    ].join(',')).join('\n');
    
    const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=shift-jis' });
    return URL.createObjectURL(blob);
  }
}
```

#### **成果物**
- ✅ 完全なCSVインポート・エクスポート機能
- ✅ リアルタイム出席管理システム
- ✅ 月次・年間集計機能
- ✅ 複数ユーザー同時編集対応
- ✅ 学生向け個人ダッシュボード

---

## 🧪 **Phase 7: テスト・デプロイ準備（3週間）**

### **7.1. テスト実装（Week 1-2）**

#### **単体テスト**
```typescript
// tests/services/attendanceService.test.ts
describe('AttendanceService', () => {
  test('出席率計算が正確であること', () => {
    const service = new AttendanceService();
    const rate = service.calculateAttendanceRate(18, 20);
    expect(rate).toBe(90);
  });
  
  test('遅刻判定が正確であること', () => {
    const service = new AttendanceService();
    const isLate = service.isLate('09:31');
    expect(isLate).toBe(true);
  });
});
```

#### **統合テスト**
```typescript
// tests/integration/attendance.test.ts
describe('出席管理統合テスト', () => {
  test('CSVインポートから表示までの流れ', async () => {
    // CSVファイルアップロード
    const file = new File(['test,data'], 'test.csv');
    await csvImporter.upload(file);
    
    // データベースに保存されたか確認
    const students = await studentService.getStudents({});
    expect(students.length).toBeGreaterThan(0);
    
    // 画面に表示されるか確認
    render(<AttendanceTable />);
    expect(screen.getByText('test')).toBeInTheDocument();
  });
});
```

### **7.2. ユーザビリティテスト（Week 2）**
- 教職員向け操作テスト
- 学生向け表示テスト
- モバイル操作テスト
- アクセシビリティテスト

### **7.3. 本番環境デプロイ（Week 3）**

#### **本番環境設定**
```bash
# Firebase プロジェクト設定（本番用）
firebase use production

# 環境変数設定
# .env.production
VITE_FIREBASE_API_KEY=本番用APIキー
VITE_FIREBASE_AUTH_DOMAIN=本番用ドメイン

# デプロイ
firebase deploy --only hosting,firestore,functions
```

#### **監視・ログ設定**
- Firebase Analytics 設定
- エラー監視（Sentry等）
- パフォーマンス監視
- セキュリティ監視

#### **成果物**
- ✅ 完全なテストスイート
- ✅ ユーザビリティテスト報告書
- ✅ 本番環境デプロイ完了
- ✅ 監視・ログシステム構築
- ✅ 運用ドキュメント

---

## 📚 **作成される全ドキュメント一覧**

### **設計書**
- `docs/system-architecture.md` - システムアーキテクチャ
- `docs/api-specification.md` - API仕様書
- `docs/database-schema.md` - データベース設計書
- `docs/component-specification.md` - コンポーネント設計書
- `docs/security-performance.md` - セキュリティ・パフォーマンス設計

### **デザイン書**
- `docs/user-flow.md` - ユーザーフロー
- `docs/wireframes/` - ワイヤーフレーム集
- `docs/responsive-design.md` - レスポンシブ設計書
- `docs/accessibility.md` - アクセシビリティ対応書
- `docs/ui-components.md` - UIコンポーネント仕様

### **実装書**
- `docs/data-migration.md` - データマイグレーション戦略
- `docs/performance-optimization.md` - パフォーマンス最適化
- `firestore.rules` - Firestoreセキュリティルール
- `firestore.indexes.json` - データベースインデックス

### **テスト・運用書**
- `docs/test-specification.md` - テスト仕様書
- `docs/deployment-guide.md` - デプロイ手順書
- `docs/operation-manual.md` - 運用マニュアル
- `docs/user-manual.md` - ユーザーマニュアル

---

## 🎯 **成功基準・完成定義**

### **機能完成基準**
- ✅ 教職員・学生双方のログイン機能
- ✅ CSV インポート（3種類）・エクスポート機能
- ✅ リアルタイム出席管理・編集機能
- ✅ 月次・年間集計表示機能
- ✅ レスポンシブ対応（PC・タブレット・スマホ）
- ✅ 5名同時接続・編集対応

### **品質基準**
- ✅ レスポンス時間5秒以内
- ✅ Firebase無料枠内での運用
- ✅ セキュリティルール適用
- ✅ アクセシビリティ対応
- ✅ 単体・統合テスト90%以上

### **運用基準**
- ✅ 月末自動バックアップ機能
- ✅ アクセスログ記録機能
- ✅ エラー監視・通知機能
- ✅ ユーザーマニュアル完備

---

この実装手順書に従って開発を進めることで、**19週間（約4.5ヶ月）**で完全なWeb版出席管理システムが完成します。

次はPhase 1の「Firebase プロジェクト作成・設定」から始めますか？
