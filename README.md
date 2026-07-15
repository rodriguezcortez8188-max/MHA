[my_hero_academia_chatbot_guide.tsx](https://github.com/user-attachments/files/30031277/my_hero_academia_chatbot_guide.tsx)
import React, { useState, useEffect, useRef } from 'react';
import { 
  MessageSquare, BookOpen, Users, Trophy, Send, Sparkles, 
  Search, Shield, Star, RefreshCw, Award, CheckCircle, XCircle, ChevronRight, Info, HelpCircle
} from 'lucide-react';

// Configuration
const apiKey = ""; // Runtime-provided API Key

// Database Mocking for Lore Sections 1, 2, 3
const UNIVERSE_DATA = {
  concept: "En un mundo donde el 80% de la población mundial posee una habilidad especial llamada 'Quirk' (Don), la sociedad se ha reestructurado en torno al heroísmo profesional. Los héroes combaten el crimen mientras los villanos desafían la paz establecida.",
  quirk_origin: "El primer Quirk registrado apareció en la ciudad de Qingqing, China, donde nació un bebé que irradiaba luz propia. A partir de ese evento, las manifestaciones se propagaron globalmente por razones aún misteriosas.",
  categories: [
    { name: "Emisor (Emitter)", desc: "Permiten generar o alterar sustancias y energías externas. Requieren concentración activa. Ejemplos: Endeavor (Hellflame), Todoroki (Mitad-Frío Mitad-Caliente)." },
    { name: "Transformación (Transformation)", desc: "Permiten al usuario alterar temporalmente su propio cuerpo física o químicamente. Ejemplos: Kirishima (Hardening), Toga (Metamorphosis)." },
    { name: "Mutante (Mutant)", desc: "Alteraciones físicas permanentes en el cuerpo del usuario. Otorgan habilidades pasivas constantes. Ejemplos: Tsuyu (Frog), Ojiro (Tail)." }
  ],
  one_for_all: "Un Quirk transferible nacido de la fusión de dos habilidades: acumular energía y pasar el propio don a otros. Creado involuntariamente por All For One para su hermano menor. Izuku Midoriya es el noveno portador.",
  all_for_one: "El don maldito de arrebatar, acumular, combinar y otorgar Quirks a voluntad propia. Ha gobernado el inframundo de Japón durante generaciones bajo el mando del archivillano All For One."
};

const CHARACTERS = [
  // Clase 1-A
  {
    id: "deku",
    name: "Izuku Midoriya",
    heroName: "Deku",
    category: "Clase 1-A",
    quirk: "One For All",
    quirkType: "Emisor / Acumulación",
    personality: "Analítico, sumamente empático, valiente y de un corazón inquebrantable.",
    desc: "El protagonista principal de la historia. Nació sin Quirk, pero su heroísmo innato impresionó a All Might, heredando su poder. A lo largo del manga, aprende a desbloquear los dones de los portadores anteriores (Látigo Negro, Flotar, Sensor de Peligro, Cortina de Humo, Fa Jin y Transmisión) para derrotar a Shigaraki Tomura y salvar el mundo.",
    avatar: "🟢"
  },
  {
    id: "dynamight",
    name: "Katsuki Bakugo",
    heroName: "Great Explosion Murder God Dynamight",
    category: "Clase 1-A",
    quirk: "Explosión",
    quirkType: "Emisor",
    personality: "Arrogante, extremadamente competitivo, fiero pero con un intelecto de combate genial.",
    desc: "Rival de Izuku. Su sudor de nitroglicerina le permite generar brutales explosiones. Pasa de ser un acosador a un verdadero héroe capaz de sacrificarse por los demás, alcanzando un despertar de Quirk masivo en la Guerra de Liberación Paranormal.",
    avatar: "💥"
  },
  {
    id: "shoto",
    name: "Shoto Todoroki",
    heroName: "Shoto",
    category: "Clase 1-A",
    quirk: "Mitad-Frío Mitad-Caliente",
    quirkType: "Emisor",
    personality: "Sereno, reflexivo, inicialmente distante, pero profundamente leal.",
    desc: "Hijo de Endeavor. Puede congelar con su lado derecho e incendiar con el izquierdo. Su arco se centra en superar el trauma familiar causado por su padre y aceptar su fuego como su propio poder, culminando en su técnica definitiva 'Fósforo' para contener a su hermano Toya (Dabi).",
    avatar: "❄️🔥"
  },
  {
    id: "uravity",
    name: "Ochaco Uraraka",
    heroName: "Uravity",
    category: "Clase 1-A",
    quirk: "Gravedad Zero",
    quirkType: "Emisor",
    personality: "Alegre, optimista, determinada y con un gran sentido de empatía.",
    desc: "Su don anula la gravedad de lo que toca. Se inspira en Deku para volverse una heroína que no solo rescata personas, sino que también 'salva a los héroes que están sufriendo'. Tiene un rol vital confrontando emocionalmente a Himiko Toga en la guerra final.",
    avatar: "🌸"
  },
  {
    id: "ingenium",
    name: "Tenya Iida",
    heroName: "Ingenium",
    category: "Clase 1-A",
    quirk: "Engine",
    quirkType: "Mutante",
    personality: "Disciplinado, hiperactivo, formal y un líder nato.",
    desc: "Posee motores orgánicos en sus pantorrillas. Asume el legado de su hermano mayor tras ser atacado por Stain. Se convierte en la columna vertebral de la clase 1-A y ayuda a rescatar a Deku de su soledad autoimpuesta.",
    avatar: "🏃‍♂️"
  },
  {
    id: "froppy",
    name: "Tsuyu Asui",
    heroName: "Froppy",
    category: "Clase 1-A",
    quirk: "Rana",
    quirkType: "Mutante",
    personality: "Tranquila, observadora, siempre dice lo que piensa con honestidad.",
    desc: "Tiene capacidades de rana (saltar, adherirse a paredes, lengua extensible, camuflaje). Es un gran apoyo emocional para toda la clase y una combatiente de rescate sobresaliente.",
    avatar: "🐸"
  },
  {
    id: "redriot",
    name: "Eijiro Kirishima",
    heroName: "Red Riot",
    category: "Clase 1-A",
    quirk: "Endurecimiento",
    quirkType: "Transformación",
    personality: "Apasionado, amigable, obsesionado con la hombría y el coraje.",
    desc: "Su cuerpo se vuelve rígido como la roca. Su forma definitiva, 'Unbreakable', le permite resistir ataques devastadores. Su valentía es clave en el arco de rescate de Eri contra Overhaul.",
    avatar: "🧱"
  },
  {
    id: "creati",
    name: "Momo Yaoyorozu",
    heroName: "Creati",
    category: "Clase 1-A",
    quirk: "Creación",
    quirkType: "Emisor",
    personality: "Intelectual, de alta alcurnia, noble y desconfiada de sus propias capacidades al inicio.",
    desc: "Puede crear cualquier objeto inerte a partir de los lípidos de su piel. Su brillante mente táctica la convierte en la vicepresidenta de la clase y líder de defensa clave frente a Gigantomachia.",
    avatar: "🛡️"
  },
  // Profesores y Pro Heroes
  {
    id: "allmight",
    name: "Toshinori Yagi",
    heroName: "All Might",
    category: "Profesores y Héroes",
    quirk: "One For All (Anteriormente)",
    quirkType: "Emisor / Traspaso",
    personality: "Carismático, imponente, con una eterna sonrisa e inmensamente protector.",
    desc: "El 'Símbolo de la Paz' y octavo portador del One For All. Tras agotar su poder en su histórica batalla final en Kamino contra All For One, se dedica al 100% a entrenar a Deku. En la guerra final, utiliza una armadura tecnológica para enfrentar a su archienemigo.",
    avatar: "💛"
  },
  {
    id: "eraserhead",
    name: "Shota Aizawa",
    heroName: "Eraser Head",
    category: "Profesores y Héroes",
    quirk: "Borrado",
    quirkType: "Emisor",
    personality: "Apático, pragmático, severo pero profundamente preocupado por sus alumnos.",
    desc: "Tutor de la clase 1-A. Anula los Quirks de cualquiera que mire directamente. Su intervención táctica es crucial para contener a Shigaraki Tomura en los momentos críticos de la gran guerra.",
    avatar: "🧣"
  },
  {
    id: "presentmic",
    name: "Hizashi Yamada",
    heroName: "Present Mic",
    category: "Profesores y Héroes",
    quirk: "Voice (Voz)",
    quirkType: "Emisor",
    personality: "Excéntrico, ruidoso, entusiasta y con un carisma digno de locutor de radio.",
    desc: "Profesor de inglés de la U.A. y gran amigo de la infancia de Aizawa. Su Don le permite amplificar su propia voz a niveles ensordecedores y destructivos. Siempre mantiene arriba los ánimos de los estudiantes en festivales y torneos.",
    avatar: "🎤"
  },
  {
    id: "midnight",
    name: "Nemuri Kayama",
    heroName: "Midnight",
    category: "Profesores y Héroes",
    quirk: "Somnambulist (Sonámbulo)",
    quirkType: "Emisor",
    personality: "Alegre, juguetona, apasionada del arte y profundamente protectora de la juventud.",
    desc: "Profesora de Historia del Arte de la U.A. Su Don emite un aroma de su cuerpo capaz de dormir instantáneamente a cualquiera que lo inhale (siendo más efectivo en hombres). Cumple un rol fundamental protegiendo a los estudiantes hasta su heroico sacrificio en la Guerra contra el Frente de Liberación.",
    avatar: "💤"
  },
  {
    id: "cementoss",
    name: "Ken Ishiyama",
    heroName: "Cementoss",
    category: "Profesores y Héroes",
    quirk: "Cement (Cemento)",
    quirkType: "Emisor",
    personality: "Sereno, sumamente educado, analítico y paciente.",
    desc: "Profesor de Literatura Moderna en la U.A. Su cuerpo está hecho de bloques similares al cemento y su Don le permite manipular cualquier superficie de este material para moldearla a voluntad, ideal para reconstruir zonas de entrenamiento y crear defensas formidables.",
    avatar: "🧱"
  },
  {
    id: "vladking",
    name: "Sekijiro Kan",
    heroName: "Vlad King",
    category: "Profesores y Héroes",
    quirk: "Blood Control (Control de Sangre)",
    quirkType: "Emisor",
    personality: "Competitivo, paternal, enérgico y muy protector de su clase.",
    desc: "Profesor tutor de la Clase 1-B. Su Don le permite manipular e inmovilizar enemigos usando su propia sangre previamente expulsada. Tiene una divertida rivalidad con la Clase 1-A, pero defiende a todos los alumnos de la U.A. por igual ante cualquier amenaza de villanos.",
    avatar: "🩸"
  },
  {
    id: "ectoplasm",
    name: "Ectoplasm",
    heroName: "Ectoplasm",
    category: "Profesores y Héroes",
    quirk: "Clones",
    quirkType: "Emisor",
    personality: "Estricto, silencioso, analítico y con una gran vocación docente.",
    desc: "Profesor de Matemáticas de la U.A. Puede producir clones ectoplásmicos de sí mismo a través de su boca para abrumar a los rivales. A pesar de su apariencia intimidante y el uso de prótesis en sus piernas, es un maestro increíble que ayuda a potenciar los dones de sus alumnos.",
    avatar: "👥"
  },
  {
    id: "thirteen",
    name: "Anan Kurose",
    heroName: "Thirteen (Trece)",
    category: "Profesores y Héroes",
    quirk: "Black Hole (Agujero Negro)",
    quirkType: "Emisor",
    personality: "Amable, educada, apasionada del rescate y la seguridad civil.",
    desc: "Heroína profesional experta en catástrofes y rescates espaciales. Su Don genera un vórtice que aspira y reduce a polvo cualquier materia a nivel molecular a través de las yemas de sus dedos. Diseñó el área de entrenamiento de rescate de la U.A. llamada U.S.J.",
    avatar: "🌌"
  },
  {
    id: "endeavor",
    name: "Enji Todoroki",
    heroName: "Endeavor",
    category: "Profesores y Héroes",
    quirk: "Hellflame",
    quirkType: "Emisor",
    personality: "Orgulloso, obsesivo con el poder, pero en un doloroso y real camino de redención.",
    desc: "Se convierte en el Héroe No. 1 tras el retiro de All Might. Su vida se derrumba al descubrir que Dabi es su primogénito supuestamente fallecido, Toya. Lucha con remordimiento extremo para salvar a su familia y detener la destrucción del país.",
    avatar: "🔥"
  },
  {
    id: "hawks",
    name: "Keigo Takami",
    heroName: "Hawks",
    category: "Profesores y Héroes",
    quirk: "Alas Rígidas",
    quirkType: "Mutante",
    personality: "Inteligente, relajado en apariencia, sumamente calculador y patriota encubierto.",
    desc: "El Héroe No. 2. Actúa como doble agente infiltrándose en el Frente de Liberación Paranormal. Es quien descubre los planes de Shigaraki y neutraliza a Twice en una de las decisiones morales más complejas del manga.",
    avatar: "🦅"
  },
  // Villanos
  {
    id: "shigaraki",
    name: "Tenko Shimura",
    heroName: "Tomura Shigaraki",
    category: "Villanos",
    quirk: "Deterioro / All For One",
    quirkType: "Emisor",
    personality: "Inestable, nihilista, impulsado por una profunda ira y sed de destrucción.",
    desc: "Líder de la Liga de Villanos. Nieto de Nana Shimura (maestra de All Might). Su don desintegra todo lo que toca. Tras ser sometido a modificaciones genéticas por el Dr. Garaki, hereda el All For One original, convirtiéndose en una fuerza apocalíptica de destrucción pura.",
    avatar: "🖐️"
  },
  {
    id: "allforone_v",
    name: "Desconocido",
    heroName: "All For One",
    category: "Villanos",
    quirk: "All For One",
    quirkType: "Emisor",
    personality: "Megalómano, manipulador supremo, calculador y sádico.",
    desc: "El señor del mal absoluto. Planificó la corrupción de Tenko Shimura para quebrar el espíritu de All Might. Su objetivo es apoderarse del One For All de Deku y someter al mundo entero bajo su yugo eterno.",
    avatar: "😈"
  },
  {
    id: "dabi",
    name: "Toya Todoroki",
    heroName: "Dabi",
    category: "Villanos",
    quirk: "Llama Azul (Cremación)",
    quirkType: "Emisor",
    personality: "Psicópata, obsesivo, frío y consumido por el odio hacia su padre.",
    desc: "Primogénito de Endeavor. Sobrevivió a un terrible accidente donde sus propias llamas lo quemaron. Revela su verdadera identidad al mundo entero para destruir la reputación de su padre, quemando su propia vida con tal de ver arder a su familia.",
    avatar: "💙🔥"
  },
  {
    id: "toga",
    name: "Himiko Toga",
    heroName: "Himiko Toga",
    category: "Villanos",
    quirk: "Metamorfosis",
    quirkType: "Transformación",
    personality: "Fascinada por la sangre, inestable, busca libertad y amor a su propia y retorcida manera.",
    desc: "Su don le permite transformarse en las personas cuya sangre consume, llegando a copiar sus Quirks si siente un amor genuino por ellas. Desarrolla una obsesión con Deku y Ochaco, siendo esta última quien la ayuda a encontrar paz antes de expirar.",
    avatar: "🩸"
  }
];

const QUIZ_QUESTIONS = [
  {
    q: "¿Quién es el noveno portador del poder One For All?",
    options: ["Katsuki Bakugo", "Izuku Midoriya", "Mirio Togata", "All Might"],
    answer: "Izuku Midoriya",
    difficulty: "Fácil"
  },
  {
    q: "¿Cómo se llama el Quirk del tutor de la clase 1-A, Shota Aizawa?",
    options: ["Borrado (Erasure)", "Ojo de Halcón", "Invisibilidad", "Control Mental"],
    answer: "Borrado (Erasure)",
    difficulty: "Fácil"
  },
  {
    q: "¿Cuál es la categoría de Quirk que genera alteraciones físicas permanentes en el cuerpo?",
    options: ["Emisor (Emitter)", "Acumulación", "Mutante (Mutant)", "Transformación"],
    answer: "Mutante (Mutant)",
    difficulty: "Fácil"
  },
  {
    q: "¿Quién es el villano principal en la película 'My Hero Academia: Heroes Rising'?",
    options: ["Nine", "Flect Turn", "Wolfram", "Chimera"],
    answer: "Nine",
    difficulty: "Media"
  },
  {
    q: "¿Cuál es el verdadero nombre del legendario héroe 'All Might'?",
    options: ["Enji Todoroki", "Keigo Takami", "Toshinori Yagi", "Tenko Shimura"],
    answer: "Toshinori Yagi",
    difficulty: "Fácil"
  },
  {
    q: "¿Cuál es el Quirk de Overhaul (Kai Chisaki)?",
    options: ["Deterioro", "Reestructuración (Desensamble y Reensamble)", "Elasticidad", "Robo de Quirks"],
    answer: "Reestructuración (Desensamble y Reensamble)",
    difficulty: "Media"
  },
  {
    q: "¿Qué héroe ocupaba el puesto número 2 antes del retiro definitivo de All Might?",
    options: ["Hawks", "Best Jeanist", "Endeavor", "Edge-shot"],
    answer: "Endeavor",
    difficulty: "Fácil"
  },
  {
    q: "¿Cómo activa Himiko Toga su Quirk de Metamorfosis?",
    options: ["Tocando la piel del objetivo", "Consumiendo la sangre del objetivo", "Mirando a los ojos al objetivo", "Sabiendo el nombre real del objetivo"],
    answer: "Consumiendo la sangre del objetivo",
    difficulty: "Fácil"
  },
  {
    q: "¿Quién es verdaderamente el letal villano de llamas azules, Dabi?",
    options: ["Un experimento de All For One", "Toya Todoroki, el hijo de Endeavor", "Un clon de Twice", "Un antiguo compañero de clase de Aizawa"],
    answer: "Toya Todoroki, el hijo de Endeavor",
    difficulty: "Fácil"
  },
  {
    q: "¿Cuál es la debilidad física inicial que sufre Ochaco Uraraka si excede el límite de su Quirk?",
    options: ["Fiebre extrema", "Pérdida de memoria", "Náuseas intensas y vómitos", "Parálisis temporal"],
    answer: "Náuseas intensas y vómitos",
    difficulty: "Fácil"
  },
  {
    q: "¿Qué Quirk pertenecía originalmente al sexto portador del One For All, llamado En?",
    options: ["Flotar (Float)", "Sensor de Peligro", "Látigo Negro (Blackwhip)", "Cortina de Humo (Smokescreen)"],
    answer: "Cortina de Humo (Smokescreen)",
    difficulty: "Difícil"
  },
  {
    q: "¿Qué organización extremista lideraba Flect Turn en la película 'World Heroes' Mission'?",
    options: ["Humarise", "Frente de Liberación de Súper Poderes", "Shie Hassaikai", "Meta Liberation Army"],
    answer: "Humarise",
    difficulty: "Media"
  },
  {
    q: "¿Cuál es el nombre real del Héroe Profesional Endeavor?",
    options: ["Enji Todoroki", "Toya Todoroki", "Natsuo Todoroki", "Shoto Todoroki"],
    answer: "Enji Todoroki",
    difficulty: "Fácil"
  },
  {
    q: "¿Cuál es el Quirk de Neito Monoma, el ruidoso alumno de la clase 1-B?",
    options: ["Duplicación", "Copiar (Copy)", "Borrado de memoria", "Predecir el futuro"],
    answer: "Copiar (Copy)",
    difficulty: "Fácil"
  },
  {
    q: "¿Cómo se llama el ataque definitivo más devastador de All Might que derrotó a All For One en Kamino?",
    options: ["Detroit Smash", "Carolina Smash", "Oklahoma Smash", "United States of Smash"],
    answer: "United States of Smash",
    difficulty: "Fácil"
  },
  {
    q: "¿Quién es la intrépida Heroína No. 5 famosa por sus descomunales patadas de conejo?",
    options: ["Ryukyu", "Mt. Lady", "Mirko", "Midnight"],
    answer: "Mirko",
    difficulty: "Media"
  },
  {
    q: "¿Cuál es el verdadero nombre de nacimiento del villano Tomura Shigaraki?",
    options: ["Tenko Shimura", "Chisaki Kai", "Jin Bubaigawara", "Oboro Shirakumo"],
    answer: "Tenko Shimura",
    difficulty: "Media"
  },
  {
    q: "¿Qué Quirk poseía All Might al nacer antes de recibir el One For All?",
    options: ["Super fuerza menor", "Flotar", "Ninguno (Quirkless)", "Inmunidad al fuego"],
    answer: "Ninguno (Quirkless)",
    difficulty: "Fácil"
  },
  {
    q: "¿Cuál es el nombre del primer portador del One For All, hermano de All For One?",
    options: ["Yoichi Shigaraki", "Hikage Shinomori", "Banjo Daigoro", "Kudo"],
    answer: "Yoichi Shigaraki",
    difficulty: "Difícil"
  },
  {
    q: "¿Quién es la talentosa estudiante de soporte de la U.A. que inventó los 'bebés' tecnológicos para la clase 1-A?",
    options: ["Mei Hatsume", "Melissa Shield", "Momo Yaoyorozu", "Itsuka Kendo"],
    answer: "Mei Hatsume",
    difficulty: "Media"
  }
];

export default function App() {
  const [activeTab, setActiveTab] = useState('characters'); // Set active to Characters to demonstrate the new space
  
  // Chat State
  const [messages, setMessages] = useState([
    {
      role: 'assistant',
      text: "¡JA, JA, JA! ¡YA ESTOY AQUÍ! ¡Soy All Might, tu consejero de la Academia U.A.! 🌟 Cuéntame, joven estudiante, ¿de qué te gustaría aprender hoy? ¿Quieres conocer el origen de los Quirks, debatir sobre mis batallas con All For One, o estás listo para realizar el Cuestionario de Licencia Provisional? ¡Escríbeme y vayamos más allá! ¡PLUS ULTRA!"
    }
  ]);
  const [inputMessage, setInputMessage] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const chatEndRef = useRef(null);

  // Character Filter State
  const [charFilter, setCharFilter] = useState('Todos');
  const [searchTerm, setSearchTerm] = useState('');
  const [selectedChar, setSelectedChar] = useState(null);

  // Q&A Character Doubt Space State
  const [doubtInput, setDoubtInput] = useState('');
  const [doubtResponse, setDoubtResponse] = useState('');
  const [isAnsweringDoubt, setIsAnsweringDoubt] = useState(false);

  // Quiz State
  const [quizStarted, setQuizStarted] = useState(false);
  const [currentQuestion, setCurrentQuestion] = useState(0);
  const [selectedAnswer, setSelectedAnswer] = useState(null);
  const [answersStatus, setAnswersStatus] = useState([]); 
  const [score, setScore] = useState(0);
  const [quizFinished, setQuizFinished] = useState(false);

  // Custom Modal State for alerts
  const [modalMessage, setModalMessage] = useState(null);

  useEffect(() => {
    if (chatEndRef.current) {
      chatEndRef.current.scrollIntoView({ behavior: 'smooth' });
    }
  }, [messages, isTyping]);

  const showNotification = (msg) => {
    setModalMessage(msg);
  };

  // Automated Quick Lore Answers for the Character Doubt Space
  const getLocalCharacterLoreAnswer = (query) => {
    const q = query.toLowerCase();
    
    if (q.includes("izuku") || q.includes("midoriya") || q.includes("deku")) {
      return "¡Ah, el Joven Midoriya! ¡Un chico extraordinario de principio a fin! Nació sin un Don, pero su noble corazón y valentía pura me demostraron que era el indicado para heredar mi poder. Es el noveno portador del One For All. Su mayor fuerza no reside solo en sus formidables golpes, sino en su inmenso deseo de salvar con una sonrisa a cualquiera que esté sufriendo. ¡Siempre va más allá! 🟢";
    }
    if (q.includes("katsuki") || q.includes("bakugo") || q.includes("bakugou") || q.includes("dynamight") || q.includes("kacchan")) {
      return "¡El joven Bakugo! ¡Un combatiente asombroso con una voluntad de hierro! Aunque su temperamento suele ser sumamente explosivo y competitivo, su deseo de ganar y ser el héroe número uno es genuino. Su Don de Explosión convierte el sudor de nitroglicerina de sus manos en brutales detonaciones. Ha madurado muchísimo y ahora entiende que proteger es indispensable para triunfar. ¡Un talento increíble! 💥";
    }
    if (q.includes("shoto") || q.includes("todoroki")) {
      return "¡El joven Shoto Todoroki! Es hijo del actual Héroe No. 1, Endeavor. Su Don 'Mitad-Frío Mitad-Caliente' es una bendición de poder absoluto: puede generar ráfagas de hielo con su lado derecho e intensas llamas con su izquierdo. Al inicio cargaba con un profundo resentimiento familiar, pero gracias al joven Midoriya comprendió que ese poder es suyo y de nadie más. ¡Es un pilar leal e indispensable! ❄️🔥";
    }
    if (q.includes("ochaco") || q.includes("uraraka") || q.includes("uravity")) {
      return "¡La joven Uraraka! Una heroína llena de empatía e ilusión. Su Don 'Gravedad Zero' le permite quitarle el peso a todo lo que toca. Al inicio buscaba ser heroína para darle una vida más cómoda a sus queridos padres, pero su convicción creció hasta convertirse en 'la heroína que cuida de los héroes cuando más sufren'. ¡Su gran corazón es luz en los momentos oscuros! 🌸";
    }
    if (q.includes("iida") || q.includes("tenya") || q.includes("ingenium")) {
      return "¡El joven Iida! El honorable presidente de la clase 1-A. Es disciplinado, pulcro y extremadamente apasionado con las reglas. Sus motores en las pantorrillas le confieren una velocidad relámpago. Tras superar la dura prueba impuesta por el asesino de héroes Stain, heredó el nombre de su hermano, Ingenium. ¡Es el motor que mantiene unido al grupo! 🏃‍♂️";
    }
    if (q.includes("present mic") || q.includes("presentmic") || q.includes("hizashi") || q.includes("yamada")) {
      return "¡Present Mic! ¡Un alma verdaderamente ruidosa pero con un corazón de oro! Mi compañero Hizashi Yamada enseña inglés en la U.A. Su Don 'Voice' le permite gritar a niveles de frecuencia ensordecedores. ¡Siempre pone el toque de radio y emoción a todo lo que hacemos en el campus! 🎤";
    }
    if (q.includes("midnight") || q.includes("nemuri") || q.includes("kayama")) {
      return "¡Midnight, la estimable Nemuri Kayama! Profesora de historia del arte y una heroína excepcional. Su Don 'Somnambulist' induce al sueño a través de un aroma corporal. Siempre creyó con pasión en el futuro de los jóvenes y peleó con orgullo para protegerlos en todo momento. Su legado de amor y valentía sigue vivo en la U.A. 💤";
    }
    if (q.includes("cementoss") || q.includes("ken") || q.includes("ishiyama")) {
      return "¡Cementoss! Ken Ishiyama es un gigante amable y un profesor de Literatura sumamente refinado. Con su Quirk 'Cement', puede manipular y dar forma a cualquier bloque de cemento de manera instantánea. ¡Es el encargado oficial de reparar la escuela tras nuestros intensos entrenamientos! 🧱";
    }
    if (q.includes("vlad king") || q.includes("sekijiro") || q.includes("vladking") || q.includes("kan")) {
      return "¡Vlad King! Sekijiro Kan es el tutor de la Clase 1-B. Aunque a veces parece obsesionado con competir contra la Clase 1-A, su amor por sus estudiantes es innegable. Su Don 'Blood Control' le permite manejar su sangre para sellar los movimientos del rival. ¡Un maestro sumamente confiable en tiempos de crisis! 🩸";
    }
    if (q.includes("ectoplasm")) {
      return "¡Ectoplasm! Nuestro maestro de matemáticas es estricto pero justo. Su Don 'Clones' le permite materializar copias de sí mismo para entrenar a varios estudiantes al mismo tiempo. Es un ejemplo viviente de determinación y esfuerzo inagotable en el campo de batalla. 👥";
    }
    if (q.includes("thirteen") || q.includes("trece") || q.includes("anan") || q.includes("kurose")) {
      return "¡Thirteen, la gran Anan Kurose! Es una heroína especialista en rescate espacial y civil. Su Don 'Black Hole' genera un agujero negro que succiona y desintegra todo lo que atrapa. Siempre enseña que los dones deben usarse para salvar vidas y no para causar destrucción de manera irresponsable. 🌌";
    }
    if (q.includes("aizawa") || q.includes("eraserhead") || q.includes("eraser")) {
      return "¡Ah, Shota Aizawa! Aunque siempre parece muy cansado e indiferente, es un maestro y héroe excepcional. Su Don 'Borrado' anula las habilidades de quienes mire directamente, y aunque le causa fatiga visual, es una de las mayores defensas de la escuela U.A. Se preocupa en secreto de cada uno de sus alumnos más de lo que aparenta. 🧣";
    }
    if (q.includes("all might") || q.includes("toshinori") || q.includes("yagi")) {
      return "¡Ese soy yo! ¡Ja, ja, ja! ¡El Símbolo de la Paz original y octavo portador del One For All! Tras agotar por completo mis llamas en mi legendario combate final contra All For One en Kamino, me retiré para dedicar mi vida entera a entrenar al joven Midoriya y al resto de la clase 1-A. ¡Aunque mi fuerza física se desvanezca, mi corazón siempre sonreirá! 💛";
    }
    if (q.includes("shigaraki") || q.includes("tomura") || q.includes("tenko")) {
      return "Tenko Shimura, conocido como Tomura Shigaraki. Es una historia trágica, pues es el nieto de mi querida maestra Nana Shimura. Su Don original es 'Deterioro', capaz de desintegrar todo lo que toca. Fue corrompido desde niño por All For One para heredar su malicia. Un villano de poder devastador que representa el dolor y las grietas sin atender de nuestra sociedad. 🖐️";
    }
    if (q.includes("dabi") || q.includes("toya") || q.includes("toya todoroki")) {
      return "¡Dabi, cuyo nombre real es Toya Todoroki! El primogénito de Endeavor. Sobrevivió a un terrible accidente donde sus potentes llamas azules (que superan en calor a las de su padre) consumieron su cuerpo. Movido por un inmenso rencor hacia su familia, se alió con la Liga de Villanos. Una dolorosa lección sobre las consecuencias de las presiones desmedidas. 💙🔥";
    }
    if (q.includes("all for one")) {
      return "El malvado supremo que ha manipulado las sombras de Japón por generaciones. Su Quirk homónimo le permite arrebatar y regalar Quirks a voluntad. Posee una mente maquiavélica dispuesta a destruir vidas solo para cumplir sus caprichos egoístas. ¡Nuestra eterna lucha de generaciones terminará cuando la esperanza gane! 😈";
    }
    if (q.includes("toga") || q.includes("himiko")) {
      return "Himiko Toga. Una joven inestable con el Don 'Metamorfosis', el cual le permite transformarse en las personas si consume su sangre. Debido a que la sociedad rechazó la naturaleza peculiar de su don, se refugió en la villanía. A pesar de sus caóticas acciones, ella solo busca amar y vivir en total libertad. 🩸";
    }

    // Default response if no match
    return "";
  };

  // Handling Character Doubts
  const handleAskDoubt = async (e) => {
    e.preventDefault();
    if (!doubtInput.trim()) return;

    const query = doubtInput;
    setIsAnsweringDoubt(true);
    setDoubtResponse("");

    // Check if we have a robust quick local response first!
    const localAnswer = getLocalCharacterLoreAnswer(query);
    if (localAnswer) {
      setTimeout(() => {
        setDoubtResponse(localAnswer);
        setIsAnsweringDoubt(false);
      }, 600); // Quick natural delay
      return;
    }

    // If not found locally, call the API to get an All Might style character summary!
    const doubtSystemPrompt = `Eres All Might (Toshinori Yagi) de My Hero Academia. Un usuario de menos de 18 años te hará una duda sobre un personaje de la serie. Responde con tu carismática personalidad de héroe (optimista, enérgico, amable, paternal, usando expresiones como '¡Ya estoy aquí!', '¡Joven!', '¡Plus Ultra!'). La respuesta debe ser apropiada para menores de edad, limpia, segura, educativa y sin violencia explícita. Mantén la explicación concisa, divertida y totalmente fiel al canon.`;

    let retries = 3;
    let delay = 1000;
    let success = false;
    let finalRep = "";

    while (retries > 0 && !success) {
      try {
        const response = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: [{ parts: [{ text: `Explícame brevemente: ${query}` }] }],
              systemInstruction: { parts: [{ text: doubtSystemPrompt }] }
            })
          }
        );

        if (!response.ok) throw new Error("API call failed");

        const data = await response.json();
        finalRep = data.candidates?.[0]?.content?.parts?.[0]?.text || "¡No te preocupes! El personaje tiene un gran potencial, pero mi conexión de señal falló temporalmente. ¡Inténtalo de nuevo!";
        success = true;
      } catch (err) {
        retries--;
        if (retries === 0) {
          finalRep = `¡Ja, ja, ja! Parece que ese personaje es un misterio para mis registros actuales, o tal vez un villano bloqueó mi base de datos. ¡Pero no te rindas, sigue buscando información sobre los mejores héroes de la U.A.!`;
        } else {
          await new Promise(resolve => setTimeout(resolve, delay));
          delay *= 2;
        }
      }
    }

    setDoubtResponse(finalRep);
    setIsAnsweringDoubt(false);
  };

  const handleSuggestionDoubt = (text) => {
    setDoubtInput(text);
  };

  // AI Generation with Exponential Backoff for general Chat
  const handleSendMessage = async (e) => {
    e.preventDefault();
    if (!inputMessage.trim()) return;

    const userMsg = inputMessage;
    setMessages(prev => [...prev, { role: 'user', text: userMsg }]);
    setInputMessage('');
    setIsTyping(true);

    const systemPrompt = `Eres All Might (Toshinori Yagi) de My Hero Academia. Eres el ex Símbolo de la Paz, el tutor de Izuku Midoriya (Deku) en la Academia U.A. Tu tono es extremadamente optimista, entusiasta, paternal, protector, carismático y lleno de energía de héroe. Hablas en español latino neutro. Usa expresiones célebres como "¡Ya estoy aquí!", "¡Joven Midoriya!", "¡Plus Ultra!", "¡Ja, ja, ja!". Tu contenido debe ser apto para todo público, seguro para menores de 18 años, sin drogas, tabaco o violencia gráfica. Responde con calidez y sabiduría heroica.`;

    let retries = 5;
    let delay = 1000;
    let success = false;
    let botReply = "";

    while (retries > 0 && !success) {
      try {
        const response = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: [{ parts: [{ text: userMsg }] }],
              systemInstruction: { parts: [{ text: systemPrompt }] }
            })
          }
        );

        if (!response.ok) throw new Error("API call failed");

        const data = await response.json();
        botReply = data.candidates?.[0]?.content?.parts?.[0]?.text || "¡No te preocupes, joven! Hubo un percance en la comunicación, ¡pero el espíritu de héroe nunca decae!";
        success = true;
      } catch (err) {
        retries--;
        if (retries === 0) {
          botReply = "¡Oh, vaya! Parece que un villano está interfiriendo con nuestra señal tecnológica. ¡Pero un héroe siempre encuentra el camino! Intenta recargar o preguntar de nuevo. ¡No te rindas!";
        } else {
          await new Promise(resolve => setTimeout(resolve, delay));
          delay *= 2;
        }
      }
    }

    setMessages(prev => [...prev, { role: 'assistant', text: botReply }]);
    setIsTyping(false);
  };

  const handleSuggestionClick = (text) => {
    setInputMessage(text);
  };

  // Quiz Logic
  const startQuiz = () => {
    setQuizStarted(true);
    setCurrentQuestion(0);
    setSelectedAnswer(null);
    setAnswersStatus([]);
    setScore(0);
    setQuizFinished(false);
  };

  const handleAnswerSelect = (option) => {
    if (selectedAnswer !== null) return; 
    setSelectedAnswer(option);
    
    const isCorrect = option === QUIZ_QUESTIONS[currentQuestion].answer;
    if (isCorrect) {
      setScore(prev => prev + 1);
    }
    setAnswersStatus(prev => [...prev, isCorrect ? 'correct' : 'incorrect']);
  };

  const handleNextQuestion = () => {
    if (currentQuestion < QUIZ_QUESTIONS.length - 1) {
      setCurrentQuestion(prev => prev + 1);
      setSelectedAnswer(null);
    } else {
      setQuizFinished(true);
    }
  };

  // Filter Characters
  const filteredChars = CHARACTERS.filter(char => {
    const matchesFilter = charFilter === 'Todos' || char.category === charFilter;
    const matchesSearch = char.name.toLowerCase().includes(searchTerm.toLowerCase()) || 
                          char.heroName.toLowerCase().includes(searchTerm.toLowerCase()) ||
                          char.quirk.toLowerCase().includes(searchTerm.toLowerCase());
    return matchesFilter && matchesSearch;
  });

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 font-sans flex flex-col selection:bg-amber-400 selection:text-slate-950">
      
      {/* Premium Hero Header */}
      <header className="bg-gradient-to-r from-blue-900 via-slate-900 to-red-900 border-b border-amber-500/30 shadow-2xl sticky top-0 z-50">
        <div className="max-w-7xl mx-auto px-4 py-3 flex flex-col md:flex-row items-center justify-between gap-4">
          
          {/* Logo & All Might Persona Badge */}
          <div className="flex items-center gap-4">
            <div className="w-12 h-12 rounded-full bg-gradient-to-tr from-amber-400 via-red-500 to-blue-600 p-0.5 flex items-center justify-center shadow-lg animate-pulse">
              <span className="text-2xl">🦸‍♂️</span>
            </div>
            <div>
              <div className="flex items-center gap-2">
                <h1 className="text-2xl font-extrabold tracking-wider bg-clip-text text-transparent bg-gradient-to-r from-amber-400 via-yellow-300 to-amber-500">
                  ALL MIGHT BOT
                </h1>
                <span className="px-2 py-0.5 text-xs font-black uppercase rounded bg-red-600 text-white tracking-widest animate-bounce">
                  U.A. High
                </span>
              </div>
              <p className="text-xs text-slate-400 font-medium">¡El Símbolo de la Paz está listo para enseñarte!</p>
            </div>
          </div>

          {/* Navigation Tabs */}
          <nav className="flex flex-wrap items-center gap-2">
            <button 
              onClick={() => setActiveTab('chat')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-sm transition-all duration-300 ${activeTab === 'chat' ? 'bg-amber-500 text-slate-950 shadow-lg shadow-amber-500/20' : 'bg-slate-800/80 hover:bg-slate-700 text-slate-300'}`}
            >
              <MessageSquare size={16} />
              Chat con All Might
            </button>
            <button 
              onClick={() => setActiveTab('universe')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-sm transition-all duration-300 ${activeTab === 'universe' ? 'bg-amber-500 text-slate-950 shadow-lg shadow-amber-500/20' : 'bg-slate-800/80 hover:bg-slate-700 text-slate-300'}`}
            >
              <BookOpen size={16} />
              Guía del Universo
            </button>
            <button 
              onClick={() => setActiveTab('characters')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-sm transition-all duration-300 ${activeTab === 'characters' ? 'bg-amber-500 text-slate-950 shadow-lg shadow-amber-500/20' : 'bg-slate-800/80 hover:bg-slate-700 text-slate-300'}`}
            >
              <Users size={16} />
              Personajes & Dudas
            </button>
            <button 
              onClick={() => setActiveTab('quiz')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg font-bold text-sm transition-all duration-300 ${activeTab === 'quiz' ? 'bg-amber-500 text-slate-950 shadow-lg shadow-amber-500/20' : 'bg-slate-800/80 hover:bg-slate-700 text-slate-300'}`}
            >
              <Trophy size={16} />
              Examen de Licencia
            </button>
          </nav>
        </div>
      </header>

      {/* Main Content Area */}
      <main className="flex-1 max-w-7xl w-full mx-auto p-4 md:p-6">
        
        {/* TAB 1: AI CHAT */}
        {activeTab === 'chat' && (
          <div className="grid grid-cols-1 lg:grid-cols-4 gap-6 h-[calc(100vh-12rem)] min-h-[500px]">
            
            {/* Left sidebar: Prompts and Motivation */}
            <div className="lg:col-span-1 bg-slate-900/80 border border-slate-800 rounded-2xl p-4 flex flex-col justify-between backdrop-blur-md">
              <div>
                <div className="flex items-center gap-2 text-amber-400 font-extrabold text-base mb-4">
                  <Sparkles size={18} className="animate-spin" />
                  <span>TEMAS POPULARES</span>
                </div>
                <p className="text-xs text-slate-400 mb-4 leading-relaxed">
                  Haz clic en cualquiera de estos temas para consultarme directamente con energía Plus Ultra:
                </p>
                <div className="space-y-2">
                  {[
                    "¿Cuál es la historia del One For All?",
                    "Explícame tu última batalla contra All For One.",
                    "¿Qué opinas del progreso del Joven Midoriya?",
                    "Háblame de los tres tipos de Quirks.",
                    "¿Cómo funciona la sociedad de héroes en el manga?",
                    "¿Cuáles son las reglas de la academia U.A.?"
                  ].map((sug, idx) => (
                    <button
                      key={idx}
                      onClick={() => handleSuggestionClick(sug)}
                      className="w-full text-left text-xs bg-slate-800/60 hover:bg-slate-800 hover:border-amber-500/50 border border-transparent p-2.5 rounded-lg transition-all duration-200 text-slate-300 font-medium"
                    >
                      💡 {sug}
                    </button>
                  ))}
                </div>
              </div>

              <div className="mt-6 bg-gradient-to-br from-amber-500/10 to-red-500/10 border border-amber-500/20 p-4 rounded-xl text-center">
                <span className="text-3xl">✊</span>
                <h4 className="text-sm font-black text-amber-400 mt-2">¡VE MÁS ALLÁ!</h4>
                <p className="text-[11px] text-slate-400 mt-1">"Un verdadero héroe no se rinde, sin importar cuántos golpes reciba. ¡Tú también puedes ser un héroe!"</p>
              </div>
            </div>

            {/* Chat Box Panel */}
            <div className="lg:col-span-3 bg-slate-900 border border-slate-800 rounded-2xl flex flex-col shadow-2xl overflow-hidden relative">
              
              {/* Chat Header */}
              <div className="bg-slate-800/50 px-6 py-4 border-b border-slate-800 flex items-center justify-between">
                <div className="flex items-center gap-3">
                  <div className="relative">
                    <span className="text-3xl">💪</span>
                    <span className="absolute bottom-0 right-0 w-3.5 h-3.5 bg-green-500 border-2 border-slate-900 rounded-full"></span>
                  </div>
                  <div>
                    <h3 className="font-bold text-slate-200">Conversación con All Might</h3>
                    <p className="text-xs text-green-400 font-semibold">Listo para motivarte</p>
                  </div>
                </div>
                <div className="text-xs bg-slate-700/50 px-3 py-1 rounded-full text-slate-300 font-medium border border-slate-600/30">
                  Modelo: Gemini 2.5 Flash
                </div>
              </div>

              {/* Chat Messages */}
              <div className="flex-1 overflow-y-auto p-6 space-y-4 max-h-[55vh]">
                {messages.map((msg, index) => (
                  <div key={index} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                    <div className={`max-w-[80%] rounded-2xl px-5 py-3.5 leading-relaxed text-sm shadow-md transition-all duration-200 ${
                      msg.role === 'user' 
                        ? 'bg-amber-500 text-slate-950 font-semibold rounded-tr-none' 
                        : 'bg-slate-800 border border-slate-700 text-slate-100 rounded-tl-none'
                    }`}>
                      {msg.role !== 'user' && (
                        <div className="text-xs text-amber-400 font-extrabold uppercase mb-1 tracking-wider">
                          All Might 👑
                        </div>
                      )}
                      <p className="whitespace-pre-wrap">{msg.text}</p>
                    </div>
                  </div>
                ))}
                
                {isTyping && (
                  <div className="flex justify-start">
                    <div className="bg-slate-800 border border-slate-700 rounded-2xl rounded-tl-none px-5 py-3 text-slate-400 text-sm flex items-center gap-2">
                      <RefreshCw className="animate-spin text-amber-400" size={16} />
                      <span>All Might está formulando palabras sabias...</span>
                    </div>
                  </div>
                )}
                <div ref={chatEndRef} />
              </div>

              {/* Chat Input */}
              <form onSubmit={handleSendMessage} className="p-4 border-t border-slate-800 bg-slate-950/50 flex gap-2">
                <input
                  type="text"
                  value={inputMessage}
                  onChange={(e) => setInputMessage(e.target.value)}
                  placeholder="Pregúntame lo que quieras de la Academia U.A. o el manga..."
                  className="flex-1 bg-slate-800 border border-slate-700 rounded-xl px-4 py-3 text-slate-200 focus:outline-none focus:ring-2 focus:ring-amber-500 text-sm transition-all"
                />
                <button
                  type="submit"
                  disabled={isTyping}
                  className="bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-6 py-3 rounded-xl flex items-center gap-2 transition-all shadow-md active:scale-95 disabled:opacity-50"
                >
                  <span>Enviar</span>
                  <Send size={16} />
                </button>
              </form>

            </div>
          </div>
        )}

        {/* TAB 2: UNIVERSE GUIDE */}
        {activeTab === 'universe' && (
          <div className="space-y-8 animate-fadeIn">
            
            {/* Header banner */}
            <div className="bg-gradient-to-r from-indigo-900 to-purple-900 border border-indigo-500/30 rounded-2xl p-6 md:p-8 relative overflow-hidden">
              <div className="absolute top-0 right-0 transform translate-x-10 -translate-y-10 text-9xl opacity-10 font-bold">U.A.</div>
              <div className="relative z-10 max-w-3xl">
                <span className="bg-indigo-500/30 text-indigo-300 font-extrabold text-xs tracking-wider uppercase px-3 py-1 rounded-full border border-indigo-400/20">
                  📖 SECCIÓN 1: Concepto y Leyes
                </span>
                <h2 className="text-3xl md:text-4xl font-extrabold text-white mt-3">El Universo de My Hero Academia</h2>
                <p className="text-slate-300 mt-2 text-sm md:text-base leading-relaxed">
                  ¿Cómo funciona una sociedad donde lo sobrenatural es cotidiano? Sumérgete en el origen de las particularidades, las leyes de control de dones y el sagrado balance del bien y el mal.
                </p>
              </div>
            </div>

            {/* Quick Cards Grid */}
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              
              <div className="bg-slate-900 border border-slate-800 p-6 rounded-2xl hover:border-amber-500/40 transition-all duration-300">
                <div className="w-10 h-10 rounded-lg bg-amber-500/10 text-amber-400 flex items-center justify-center font-bold text-xl mb-4">🌍</div>
                <h3 className="text-lg font-extrabold text-slate-200 mb-2">Concepto Principal</h3>
                <p className="text-slate-400 text-sm leading-relaxed">{UNIVERSE_DATA.concept}</p>
              </div>

              <div className="bg-slate-900 border border-slate-800 p-6 rounded-2xl hover:border-amber-500/40 transition-all duration-300">
                <div className="w-10 h-10 rounded-lg bg-amber-500/10 text-amber-400 flex items-center justify-center font-bold text-xl mb-4">✨</div>
                <h3 className="text-lg font-extrabold text-slate-200 mb-2">Origen de los Quirks</h3>
                <p className="text-slate-400 text-sm leading-relaxed">{UNIVERSE_DATA.quirk_origin}</p>
              </div>

              <div className="bg-slate-900 border border-slate-800 p-6 rounded-2xl hover:border-amber-500/40 transition-all duration-300">
                <div className="w-10 h-10 rounded-lg bg-amber-500/10 text-amber-400 flex items-center justify-center font-bold text-xl mb-4">🎓</div>
                <h3 className="text-lg font-extrabold text-slate-200 mb-2">La Ley de Quirks</h3>
                <p className="text-slate-400 text-sm leading-relaxed">
                  El uso público de Quirks está estrictamente regulado. Los civiles tienen prohibido manifestar sus dones libremente en la vía pública sin licencia oficial para prevenir catástrofes.
                </p>
              </div>

            </div>

            {/* Quirk Categories Sub-section */}
            <div className="bg-slate-900 border border-slate-800 rounded-2xl p-6">
              <h3 className="text-xl font-extrabold text-slate-200 mb-6 flex items-center gap-2">
                <span className="text-2xl">🧬</span> Categorías Fundamentales de Quirks
              </h3>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                {UNIVERSE_DATA.categories.map((cat, i) => (
                  <div key={i} className="bg-slate-950 border border-slate-800 p-5 rounded-xl">
                    <span className="text-xs bg-amber-500/15 text-amber-400 font-bold px-2 py-1 rounded">Categoría {i+1}</span>
                    <h4 className="text-md font-bold text-slate-200 mt-3 mb-2">{cat.name}</h4>
                    <p className="text-slate-400 text-xs leading-relaxed">{cat.desc}</p>
                  </div>
                ))}
              </div>
            </div>

            {/* Destiny Clash: OFA vs AFO */}
            <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
              
              <div className="bg-gradient-to-br from-emerald-950/60 to-slate-900 border border-emerald-500/20 p-6 rounded-2xl">
                <div className="flex items-center gap-3 mb-4">
                  <span className="text-3xl">🟢</span>
                  <div>
                    <h3 className="font-black text-lg text-emerald-400">One For All (Uno Para Todos)</h3>
                    <p className="text-xs text-slate-400">El sagrado fuego que une esperanzas</p>
                  </div>
                </div>
                <p className="text-slate-300 text-sm leading-relaxed">{UNIVERSE_DATA.one_for_all}</p>
              </div>

              <div className="bg-gradient-to-br from-red-950/60 to-slate-900 border border-red-500/20 p-6 rounded-2xl">
                <div className="flex items-center gap-3 mb-4">
                  <span className="text-3xl">😈</span>
                  <div>
                    <h3 className="font-black text-lg text-red-400">All For One (Todos Para Uno)</h3>
                    <p className="text-xs text-slate-400">La avaricia del mal absoluto</p>
                  </div>
                </div>
                <p className="text-slate-300 text-sm leading-relaxed">{UNIVERSE_DATA.all_for_one}</p>
              </div>

            </div>

          </div>
        )}

        {/* TAB 3: CHARACTERS, PROFILES AND USER DOUBTS SPACE */}
        {activeTab === 'characters' && (
          <div className="space-y-6 animate-fadeIn">
            
            {/* NEW SECTION: Dudas de Personajes (Character Doubt Space) */}
            <div className="bg-gradient-to-r from-slate-900 via-blue-950 to-slate-900 border border-blue-500/30 p-6 rounded-2xl shadow-xl">
              <div className="flex items-center gap-3 mb-4">
                <div className="w-10 h-10 rounded-full bg-amber-500/10 text-amber-400 flex items-center justify-center">
                  <HelpCircle size={24} className="animate-bounce" />
                </div>
                <div>
                  <h3 className="text-xl font-extrabold text-slate-100 flex items-center gap-2">
                    Consultorio de Dudas sobre Personajes
                    <span className="px-2 py-0.5 text-[10px] bg-amber-500 text-slate-950 font-black rounded uppercase">Nuevo</span>
                  </h3>
                  <p className="text-xs text-slate-400">Escribe cualquier duda sobre un estudiante, profesor de la U.A. o villano, ¡y te contestaré!</p>
                </div>
              </div>

              <form onSubmit={handleAskDoubt} className="space-y-4">
                <div className="flex gap-2">
                  <input
                    type="text"
                    value={doubtInput}
                    onChange={(e) => setDoubtInput(e.target.value)}
                    placeholder="Ejemplo: ¿Quién es Present Mic? o ¿Qué poderes tiene Thirteen?"
                    className="flex-1 bg-slate-950 border border-slate-800 rounded-xl px-4 py-3 text-sm text-slate-200 focus:outline-none focus:ring-1 focus:ring-amber-500 placeholder:text-slate-600"
                  />
                  <button
                    type="submit"
                    disabled={isAnsweringDoubt}
                    className="bg-amber-500 hover:bg-amber-400 disabled:opacity-50 text-slate-950 font-extrabold px-5 rounded-xl text-xs flex items-center gap-2 transition-all"
                  >
                    {isAnsweringDoubt ? (
                      <RefreshCw size={16} className="animate-spin" />
                    ) : (
                      <>
                        <span>Preguntar</span>
                        <Send size={14} />
                      </>
                    )}
                  </button>
                </div>

                {/* Question suggestions */}
                <div className="flex flex-wrap gap-2 items-center">
                  <span className="text-[11px] text-slate-500 font-bold uppercase">Preguntas de Profesores:</span>
                  {[
                    "¿Quién es Present Mic?",
                    "¿Quién es Midnight?",
                    "¿Qué hace Vlad King?",
                    "¿Qué hace Thirteen?"
                  ].map((sug, i) => (
                    <button
                      key={i}
                      type="button"
                      onClick={() => handleSuggestionDoubt(sug)}
                      className="text-[11px] bg-slate-800/80 hover:bg-slate-800 hover:text-amber-400 text-slate-400 px-3 py-1 rounded-full border border-slate-700/50 transition-all"
                    >
                      {sug}
                    </button>
                  ))}
                </div>
              </form>

              {/* Bot Response Panel */}
              {(doubtResponse || isAnsweringDoubt) && (
                <div className="mt-5 p-4 bg-slate-950/80 border border-slate-800 rounded-xl animate-fadeIn">
                  <div className="flex items-center gap-2 text-xs text-amber-400 font-extrabold uppercase mb-2 tracking-widest">
                    <span>👑 All Might responde:</span>
                  </div>
                  {isAnsweringDoubt ? (
                    <div className="flex items-center gap-2 text-xs text-slate-500 italic">
                      <RefreshCw size={14} className="animate-spin text-amber-500" />
                      <span>Pensando y sonriendo con energía...</span>
                    </div>
                  ) : (
                    <p className="text-sm text-slate-200 leading-relaxed font-medium whitespace-pre-wrap">
                      {doubtResponse}
                    </p>
                  )}
                </div>
              )}
            </div>

            {/* Standard Filters Header */}
            <div className="bg-slate-900 border border-slate-800 p-6 rounded-2xl flex flex-col md:flex-row gap-4 items-center justify-between">
              <div>
                <h2 className="text-2xl font-extrabold text-slate-200">🦸‍♀️ SECCIÓN 2 & 3: Perfil de Personajes</h2>
                <p className="text-slate-400 text-xs mt-1">Busca y analiza la personalidad, quirk e historia de cada héroe y villano de la academia.</p>
              </div>

              {/* Search input */}
              <div className="relative w-full md:w-72">
                <Search size={16} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" />
                <input
                  type="text"
                  placeholder="Buscar por nombre o quirk..."
                  value={searchTerm}
                  onChange={(e) => setSearchTerm(e.target.value)}
                  className="w-full bg-slate-800 border border-slate-700 pl-10 pr-4 py-2 rounded-xl text-sm text-slate-200 focus:outline-none focus:ring-1 focus:ring-amber-500"
                />
              </div>
            </div>

            {/* Category tabs */}
            <div className="flex flex-wrap gap-2">
              {['Todos', 'Clase 1-A', 'Profesores y Héroes', 'Villanos'].map((cat, i) => (
                <button
                  key={i}
                  onClick={() => setCharFilter(cat)}
                  className={`px-4 py-2 rounded-xl text-xs font-bold uppercase tracking-wider transition-all duration-200 ${charFilter === cat ? 'bg-amber-500 text-slate-950 font-black' : 'bg-slate-900 text-slate-400 hover:bg-slate-800'}`}
                >
                  {cat}
                </button>
              ))}
            </div>

            {/* Character grid */}
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
              {filteredChars.map((char) => (
                <div 
                  key={char.id}
                  onClick={() => setSelectedChar(char)}
                  className="bg-slate-900 border border-slate-800 hover:border-amber-500/50 rounded-2xl p-5 cursor-pointer transition-all duration-300 hover:-translate-y-1 shadow-lg group relative overflow-hidden"
                >
                  <div className="absolute top-0 right-0 w-24 h-24 bg-gradient-to-bl from-amber-500/10 to-transparent rounded-bl-full pointer-events-none"></div>
                  
                  <div className="flex items-center gap-3 mb-3">
                    <span className="text-3xl">{char.avatar}</span>
                    <div>
                      <h3 className="font-extrabold text-slate-200 group-hover:text-amber-400 transition-colors">{char.name}</h3>
                      <p className="text-xs text-slate-400 font-semibold">{char.heroName}</p>
                    </div>
                  </div>

                  <div className="space-y-1 mb-4">
                    <div className="text-[11px] text-amber-500 font-extrabold tracking-wider uppercase">{char.category}</div>
                    <div className="text-xs text-slate-300">
                      <strong className="text-slate-400">Quirk:</strong> {char.quirk}
                    </div>
                  </div>

                  <div className="text-xs text-slate-400 line-clamp-2 leading-relaxed animate-fadeIn">
                    {char.desc}
                  </div>

                  <div className="mt-4 flex items-center gap-1 text-xs text-amber-400 font-bold group-hover:gap-2 transition-all">
                    <span>Ver perfil detallado</span>
                    <ChevronRight size={14} />
                  </div>
                </div>
              ))}
            </div>

            {/* Character Profile Modal */}
            {selectedChar && (
              <div className="fixed inset-0 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4 z-50 animate-fadeIn">
                <div className="bg-slate-900 border-2 border-amber-500 max-w-2xl w-full rounded-2xl shadow-2xl overflow-hidden">
                  
                  {/* Modal Header */}
                  <div className="bg-slate-800 p-6 flex justify-between items-start border-b border-slate-700">
                    <div className="flex items-center gap-4">
                      <span className="text-5xl">{selectedChar.avatar}</span>
                      <div>
                        <h3 className="text-2xl font-black text-slate-100">{selectedChar.name}</h3>
                        <p className="text-amber-400 font-extrabold tracking-wide uppercase text-xs">{selectedChar.heroName || "Sin Nombre de Héroe"}</p>
                      </div>
                    </div>
                    <button 
                      onClick={() => setSelectedChar(null)}
                      className="bg-slate-700 hover:bg-slate-600 text-slate-300 p-2 rounded-lg text-sm font-bold transition-all"
                    >
                      Cerrar
                    </button>
                  </div>

                  {/* Modal Body */}
                  <div className="p-6 space-y-4">
                    
                    <div className="grid grid-cols-2 gap-4">
                      <div className="bg-slate-950 p-3 rounded-xl border border-slate-800">
                        <span className="text-xs text-slate-500 font-extrabold tracking-wider uppercase">Quirk</span>
                        <p className="text-sm font-bold text-slate-200 mt-1">{selectedChar.quirk}</p>
                      </div>
                      <div className="bg-slate-950 p-3 rounded-xl border border-slate-800">
                        <span className="text-xs text-slate-500 font-extrabold tracking-wider uppercase">Tipo de Quirk</span>
                        <p className="text-sm font-bold text-slate-200 mt-1">{selectedChar.quirkType}</p>
                      </div>
                    </div>

                    <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
                      <span className="text-xs text-slate-500 font-extrabold tracking-wider uppercase">Personalidad</span>
                      <p className="text-xs text-slate-300 mt-1 leading-relaxed">{selectedChar.personality}</p>
                    </div>

                    <div className="bg-slate-950 p-4 rounded-xl border border-slate-800">
                      <span className="text-xs text-slate-500 font-extrabold tracking-wider uppercase">Rol e Historia</span>
                      <p className="text-xs text-slate-300 mt-1 leading-relaxed">{selectedChar.desc}</p>
                    </div>

                  </div>

                </div>
              </div>
            )}

          </div>
        )}

        {/* TAB 4: INTERACTIVE QUIZ */}
        {activeTab === 'quiz' && (
          <div className="max-w-3xl mx-auto space-y-6 animate-fadeIn">
            
            {/* Intro Quiz view */}
            {!quizStarted && (
              <div className="bg-slate-900 border border-slate-800 p-8 rounded-2xl text-center space-y-6 shadow-xl">
                <div className="w-20 h-20 bg-amber-500/10 text-amber-400 rounded-full flex items-center justify-center text-4xl mx-auto border border-amber-500/30">
                  🏆
                </div>
                <div className="space-y-2">
                  <span className="text-xs bg-red-600 text-white font-black px-3 py-1 rounded-full uppercase tracking-widest">
                    SECCIÓN 4: Examen Oficial
                  </span>
                  <h2 className="text-3xl font-black text-slate-100">Examen de Licencia Provisional de Héroe</h2>
                  <p className="text-slate-400 text-sm max-w-lg mx-auto">
                    Demuestra que posees la sabiduría táctica e intelectual de un verdadero héroe de la Academia U.A. Responde correctamente las 20 preguntas del examen oficial.
                  </p>
                </div>

                <div className="grid grid-cols-3 gap-4 max-w-md mx-auto text-center">
                  <div className="bg-slate-950 p-3 rounded-xl border border-slate-800">
                    <span className="block text-2xl font-bold text-amber-400">20</span>
                    <span className="text-xs text-slate-500">Preguntas</span>
                  </div>
                  <div className="bg-slate-950 p-3 rounded-xl border border-slate-800">
                    <span className="block text-2xl font-bold text-emerald-400">16+</span>
                    <span className="text-xs text-slate-500">Para aprobar</span>
                  </div>
                  <div className="bg-slate-950 p-3 rounded-xl border border-slate-800">
                    <span className="block text-2xl font-bold text-red-500">Varios</span>
                    <span className="text-xs text-slate-500">Niveles</span>
                  </div>
                </div>

                <button
                  onClick={startQuiz}
                  className="bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold px-8 py-3.5 rounded-xl text-base tracking-wider shadow-lg active:scale-95 transition-all w-full sm:w-auto"
                >
                  ¡COMENZAR EL EXAMEN! ¡PLUS ULTRA!
                </button>
              </div>
            )}

            {/* Active Quiz view */}
            {quizStarted && !quizFinished && (
              <div className="bg-slate-900 border border-slate-800 rounded-2xl shadow-xl overflow-hidden">
                
                {/* Progress bar */}
                <div className="h-2 bg-slate-950 relative">
                  <div 
                    className="h-full bg-gradient-to-r from-amber-500 to-yellow-300 transition-all duration-300"
                    style={{ width: `${((currentQuestion + 1) / QUIZ_QUESTIONS.length) * 100}%` }}
                  ></div>
                </div>

                {/* Card Header */}
                <div className="px-6 py-4 bg-slate-800/40 border-b border-slate-800 flex items-center justify-between">
                  <span className="text-xs text-slate-400 font-extrabold tracking-wider uppercase">
                    Pregunta {currentQuestion + 1} de {QUIZ_QUESTIONS.length}
                  </span>
                  <span className={`text-[11px] font-black uppercase px-2 py-0.5 rounded ${
                    QUIZ_QUESTIONS[currentQuestion].difficulty === 'Fácil' ? 'bg-green-600/20 text-green-400' :
                    QUIZ_QUESTIONS[currentQuestion].difficulty === 'Media' ? 'bg-amber-500/20 text-amber-400' :
                    'bg-red-500/20 text-red-400'
                  }`}>
                    {QUIZ_QUESTIONS[currentQuestion].difficulty}
                  </span>
                </div>

                {/* Card Body */}
                <div className="p-6 md:p-8 space-y-6">
                  <h3 className="text-lg md:text-xl font-bold text-slate-100 leading-relaxed">
                    {QUIZ_QUESTIONS[currentQuestion].q}
                  </h3>

                  {/* Options List */}
                  <div className="grid grid-cols-1 gap-3">
                    {QUIZ_QUESTIONS[currentQuestion].options.map((option, idx) => {
                      const isSelected = selectedAnswer === option;
                      const isCorrect = option === QUIZ_QUESTIONS[currentQuestion].answer;
                      
                      let optionStyle = "bg-slate-950/60 hover:bg-slate-950 border-slate-800 text-slate-300";
                      
                      if (selectedAnswer !== null) {
                        if (isCorrect) {
                          optionStyle = "bg-green-600/20 border-green-500 text-green-300 font-bold";
                        } else if (isSelected) {
                          optionStyle = "bg-red-600/20 border-red-500 text-red-300 font-bold";
                        } else {
                          optionStyle = "bg-slate-950/20 border-slate-800/40 opacity-50 text-slate-400";
                        }
                      }

                      return (
                        <button
                          key={idx}
                          onClick={() => handleAnswerSelect(option)}
                          disabled={selectedAnswer !== null}
                          className={`w-full text-left p-4 rounded-xl border text-sm transition-all flex items-center justify-between ${optionStyle}`}
                        >
                          <span>{option}</span>
                          {selectedAnswer !== null && isCorrect && <CheckCircle className="text-green-400" size={18} />}
                          {selectedAnswer !== null && isSelected && !isCorrect && <XCircle className="text-red-400" size={18} />}
                        </button>
                      );
                    })}
                  </div>
                </div>

                {/* Card Footer */}
                <div className="px-6 py-4 bg-slate-950/50 border-t border-slate-800 flex justify-end">
                  <button
                    onClick={handleNextQuestion}
                    disabled={selectedAnswer === null}
                    className="bg-amber-500 hover:bg-amber-400 text-slate-950 disabled:opacity-50 font-black px-6 py-2.5 rounded-xl text-sm flex items-center gap-1 transition-all"
                  >
                    <span>{currentQuestion === QUIZ_QUESTIONS.length - 1 ? "Finalizar" : "Siguiente"}</span>
                    <ChevronRight size={16} />
                  </button>
                </div>

              </div>
            )}

            {/* Quiz Result view */}
            {quizFinished && (
              <div className="bg-slate-900 border border-slate-800 p-8 rounded-2xl shadow-xl text-center space-y-6">
                
                <div className="w-24 h-24 bg-gradient-to-tr from-amber-400 to-yellow-300 rounded-full flex items-center justify-center text-4xl mx-auto shadow-lg">
                  {score >= 16 ? "🎖️" : "📚"}
                </div>

                <div className="space-y-2">
                  <h2 className="text-3xl font-black text-slate-100">
                    {score >= 16 ? "¡Felicidades, Héroe Oficial!" : "¡Aún falta entrenamiento!"}
                  </h2>
                  <p className="text-slate-400 text-sm max-w-md mx-auto">
                    {score >= 16 
                      ? "Has demostrado un conocimiento absoluto del universo de héroes. ¡Has aprobado el examen de Licencia Provisional con honores!" 
                      : "No te desanimes, joven. Los héroes tropiezan, pero siempre se levantan más fuertes para seguir adelante. ¡Vuelve a estudiar y supérate!"
                    }
                  </p>
                </div>

                <div className="bg-slate-950 border border-slate-800 p-6 rounded-xl max-w-sm mx-auto">
                  <span className="text-xs text-slate-500 font-extrabold uppercase block tracking-wider">Tu Puntuación Final</span>
                  <span className="text-4xl font-black text-amber-400">{score} / {QUIZ_QUESTIONS.length}</span>
                  <p className="text-[11px] text-slate-400 mt-2">Correctas: {score} | Incorrectas: {QUIZ_QUESTIONS.length - score}</p>
                </div>

                {score >= 16 && (
                  <div className="border border-dashed border-amber-500/50 p-5 rounded-xl bg-amber-500/5 max-w-md mx-auto">
                    <span className="text-xs text-amber-400 font-black tracking-widest uppercase">LICENCIA OFICIAL ADQUIRIDA</span>
                    <div className="text-slate-200 font-bold text-sm mt-2">Academia U.A. - Licencia de Héroe Provisional</div>
                    <div className="text-xs text-slate-500 mt-1">Autorizado para el uso defensivo de dones bajo supervisión.</div>
                  </div>
                )}

                <div className="flex flex-col sm:flex-row gap-3 justify-center">
                  <button
                    onClick={startQuiz}
                    className="bg-amber-500 hover:bg-amber-400 text-slate-950 font-black px-6 py-3 rounded-xl text-sm transition-all active:scale-95"
                  >
                    Reintentar Examen
                  </button>
                  <button
                    onClick={() => setActiveTab('chat')}
                    className="bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold px-6 py-3 rounded-xl text-sm transition-all"
                  >
                    Volver a Consultar con All Might
                  </button>
                </div>

              </div>
            )}

          </div>
        )}

      </main>

      {/* Footer */}
      <footer className="bg-slate-950 border-t border-slate-800 py-6 text-center text-slate-500 text-xs">
        <div className="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row justify-between items-center gap-4">
          <p>© 2026 Academia U.A. - All Might Bot. Hecho para verdaderos héroes de todas las edades.</p>
          <div className="flex gap-4 font-bold text-slate-400">
            <span className="hover:text-amber-400 cursor-pointer">¡PLUS ULTRA!</span>
          </div>
        </div>
      </footer>

      {/* Alert Custom Modal */}
      {modalMessage && (
        <div className="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center p-4 z-50">
          <div className="bg-slate-900 border border-slate-800 p-6 rounded-xl max-w-sm w-full space-y-4 text-center">
            <h4 className="text-lg font-bold text-slate-100">Notificación U.A.</h4>
            <p className="text-xs text-slate-300 leading-relaxed">{modalMessage}</p>
            <button 
              onClick={() => setModalMessage(null)}
              className="bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-4 py-2 rounded-lg text-xs"
            >
              Entendido
            </button>
          </div>
        </div>
      )}

    </div>
  );
}
