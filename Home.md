
public class DataController : 

@RequestMapping("/CreditKindOfSemester")
	public String CreditKindOfSemester(Model model) 메소드는 학기별 학점을 리턴합니다

@RequestMapping("/CourseKindOfSemester")
	public String CourseKindOfSemester(Model model, String year, String semester) 메소드는 학기별 과목을 리턴합니다

@RequestMapping("/registercourses")
	public String registercourses(Model model) 메소드는 수강등록된 과목을 리턴합니다

@RequestMapping("/doregister")
	public String doRegister(Model model, @Valid CourseAndCredit course, BindingResult result) 메소드는 수강신청을 합니다

@RequestMapping("/CourseRegistereds")
	public String showCourseRegistered(Model model) 메소드는 수강신청이 완료된 리스트들을 보여줍니다





@Controller
public class HomeController 메소드는 홈컨트롤러로 루트페이지로 돌아오게하는 역할을 합니다





public class DataDAO는 public class DataService에 DB를 달라고 요청합니다





public class CourseAndCredit는 
this.year = year;
		this.semester = semester;
		this.courseCode = courseCode;
		this.courseName = courseName;
		this.kind = kind;
		this.credit = credit;
등을 가져옵니다





public class DataService는 Mysql과 연동시켜 DB를 얻어오고 보내는 역할을 합니다 