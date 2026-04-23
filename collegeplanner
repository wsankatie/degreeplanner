import React, { useEffect, useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle, CardDescription } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Progress } from "@/components/ui/progress";
import { Badge } from "@/components/ui/badge";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Checkbox } from "@/components/ui/checkbox";
import { ExternalLink, GraduationCap, BookOpen, CheckCircle2, Circle, AlertCircle, RotateCcw, Sprout, Briefcase, Wheat } from "lucide-react";

const BULLETIN_URL = "https://bulletins.psu.edu/undergraduate/colleges/agricultural-sciences/turfgrass-science-bs/";
const GEN_ED_URL = "https://bulletins.psu.edu/undergraduate/general-education/baccalaureate-degree-general-education-program/";
const AGRONOMY_MINOR_URL = "https://bulletins.psu.edu/undergraduate/colleges/agricultural-sciences/agronomy-minor/";
const STORAGE_KEY = "psu-turf-progress-tracker";

const STATUS = {
  NOT_STARTED: "Not started",
  IN_PROGRESS: "In progress",
  COMPLETED: "Completed",
} as const;

type StatusValue = (typeof STATUS)[keyof typeof STATUS];

type Course = {
  code: string;
  title: string;
  credits: number;
  category: string;
  requirement: string;
  minGrade: string;
  bulletin: string;
  status: StatusValue;
  grade: string;
  semester: string;
};

type ProfessionalCourseOption = {
  code: string;
  title: string;
  credits: number;
  note?: string;
};

type ProfessionalCourseSelection = {
  id: number;
  code: string;
  title: string;
  credits: number;
  minGrade: string;
  status: StatusValue;
  grade: string;
  semester: string;
  countsTowardBolded?: boolean;
  note?: string;
  sourceGroup: "Professional Agriculture" | "Professional Management";
};

type GenEdBucket = {
  key: string;
  label: string;
  requiredCredits: number;
  bulletin: string;
};

type GenEdCourse = {
  id: number;
  code: string;
  title: string;
  bucket: string;
  credits: number;
  status: StatusValue;
  grade: string;
  countTowardTotal: boolean;
};

type MinorCourse = {
  code: string;
  title: string;
  credits: number;
  group: string;
  minGrade: string;
  uniqueOnly: boolean;
  status: StatusValue;
  grade: string;
  semester: string;
};

type SavedState = {
  courses: Course[];
  genEdCourses: GenEdCourse[];
  agronomyMinorCourses: MinorCourse[];
  profAgSelections: ProfessionalCourseSelection[];
  profMgmtSelections: ProfessionalCourseSelection[];
  studentName: string;
};

type GradePointCourse = {
  credits: number;
  grade: string;
};

const GRADES = ["A", "A-", "B+", "B", "B-", "C+", "C", "D", "F", "S", "U", "T"];
const LETTER_GRADE_ORDER = ["A", "A-", "B+", "B", "B-", "C+", "C", "D", "F"];
const PROFESSIONAL_MGMT_BOLDED_CODES = new Set<string>([]);

const initialCoursesBase = [
  { code: "ENGL 15", title: "Rhetoric and Composition", credits: 3, category: "Major Courses", requirement: "GWS", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "CAS 100", title: "Effective Speech", credits: 3, category: "Major Courses", requirement: "GWS", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "MATH 21", title: "College Algebra", credits: 3, category: "Major Courses", requirement: "GQ", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "STAT 200", title: "Elementary Statistics", credits: 4, category: "Major Courses", requirement: "GQ", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "SOILS 101", title: "Introductory Soil Science", credits: 3, category: "Major Courses", requirement: "GN", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "METEO 3 or 101", title: "Weather and Climate Course", credits: 3, category: "Major Courses", requirement: "GN", minGrade: "", bulletin: BULLETIN_URL },
  { code: "BIOL 127 or HORT 101", title: "Plant Biology / Horticulture Option", credits: 3, category: "Major Courses", requirement: "GN", minGrade: "", bulletin: BULLETIN_URL },
  { code: "PLANT 150S", title: "Be a Master Student", credits: 2, category: "Major Courses", requirement: "Required", minGrade: "", bulletin: BULLETIN_URL },
  { code: "CHEM 110 or 130", title: "Chemistry Requirement", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "CHEM 202", title: "Fundamentals of Organic Chemistry I", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "AGBM 106", title: "Agribusiness Problem Solving", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "ENT 317", title: "Turfgrass Insect Pest Management", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "PPEM 412", title: "Turfgrass Disease Management", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 230", title: "Turfgrass Pesticides", credits: 1, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 235", title: "The Turfgrass", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 238", title: "Turf and Ornamental Weed Control", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 307", title: "Golf Course Irrigation and Drainage", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 425", title: "Turfgrass Cultural Systems", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 434", title: "Turfgrass Edaphology", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 435", title: "Turfgrass Nutrition", credits: 4, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 436W", title: "Case Studies in Turfgrass Management", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "C", bulletin: BULLETIN_URL },
  { code: "TURF 490", title: "Colloquium", credits: 1, category: "Major Courses", requirement: "Prescribed", minGrade: "", bulletin: BULLETIN_URL },
  { code: "TURF 495", title: "Internship", credits: 3, category: "Major Courses", requirement: "Prescribed", minGrade: "", bulletin: BULLETIN_URL },
  { code: "Elective", title: "Elective", credits: 1, category: "Elective", requirement: "Elective", minGrade: "", bulletin: BULLETIN_URL },
] as const;

const PROFESSIONAL_AG_OPTIONS: ProfessionalCourseOption[] = [
  { code: "AG 100", title: "Job Placement Skills and Strategies", credits: 1 },
  { code: "AG 160", title: "Introduction to Issues and Ethics in Agriculture", credits: 3 },
  { code: "AGECO 121", title: "Plant Stress: It's Not Easy Being Green", credits: 3 },
  { code: "AGECO 122 / METEO 122", title: "Atmospheric Environment: Growing in the Wind", credits: 3 },
  { code: "AGECO 134N", title: "Sustainable Agricultural Science and Policy", credits: 3 },
  { code: "AGECO 457 / ENT 457", title: "Principles of Integrated Pest Management", credits: 3, note: "Prereq" },
  { code: "AGRO 28", title: "Principles of Crop Management", credits: 3 },
  { code: "AGRO 460", title: "Advances & Applications of Plant Biotechnology", credits: 3, note: "Prereq" },
  { code: "ANSC 215", title: "Pets in Society", credits: 3 },
  { code: "ASM 327", title: "Soil & Water Resource Management", credits: 3 },
  { code: "ASTRO 1", title: "Astronomical Universe", credits: 3 },
  { code: "ASTRO 5", title: "The Sky and Planets", credits: 3 },
  { code: "ASTRO 6", title: "Stars, Galaxies, and the Universe", credits: 3 },
  { code: "ASTRO 10", title: "Elementary Astronomy", credits: 2 },
  { code: "ASTRO 11", title: "Elementary Astronomy Laboratory", credits: 1 },
  { code: "BIOL 220W", title: "Biology: Populations and Communities", credits: 4, note: "Prereq" },
  { code: "BIOL 222", title: "Genetics", credits: 3, note: "Prereq" },
  { code: "BIOL 230W", title: "Biology: Molecules and Cells", credits: 4, note: "Prereq" },
  { code: "BIOL 240W", title: "Biology: Function and Development of Organisms", credits: 4, note: "Prereq" },
  { code: "BIOL 407", title: "Plant Developmental Anatomy", credits: 3, note: "Prereq" },
  { code: "BIOL 414", title: "Taxonomy of Seed Plants", credits: 3, note: "Prereq" },
  { code: "BIOL 424", title: "Seeds of Change: The Uses of Plants", credits: 3, note: "Prereq" },
  { code: "BIOL 425 / PPATH 425", title: "Biology of Fungi", credits: 4, note: "Prereq" },
  { code: "BIOL 441", title: "Plant Physiology", credits: 3, note: "Prereq" },
  { code: "BIOL 446", title: "Physiological Ecology", credits: 3, note: "Prereq" },
  { code: "BIOL 448", title: "Ecology of Plant Reproduction", credits: 3, note: "Prereq" },
  { code: "BIOL 459 / HORT 459", title: "Plant Tissue Culture & Biotechnology", credits: 3, note: "Prereq" },
  { code: "BIOL 463", title: "General Ecology", credits: 3, note: "Prereq" },
  { code: "BISC 3", title: "Environmental Science", credits: 3 },
  { code: "BMB 201", title: "Elementary Biochemistry", credits: 3, note: "Prereq" },
  { code: "BMB 202", title: "Elementary Biochemistry Laboratory", credits: 1, note: "Prereq" },
  { code: "EARTH 2", title: "The Earth System & Global Change", credits: 3 },
  { code: "EARTH 100", title: "Environment Earth", credits: 3 },
  { code: "EARTH 101", title: "Natural Disasters: Hollywood vs. Reality", credits: 3 },
  { code: "EARTH 103N", title: "Earth in the Future: Predicting Climate Change & Its Impacts Over the Next Century", credits: 3 },
  { code: "EARTH 104N", title: "Climate, Energy & Our Future", credits: 3 },
  { code: "EARTH 107N", title: "Coastal Processes, Hazards & Society", credits: 3 },
  { code: "EARTH 111N", title: "Water: Science & Society", credits: 3 },
  { code: "EGEE 101", title: "Energy & the Environment", credits: 3 },
  { code: "EGEE 102", title: "Energy Conservation for Environment Protection", credits: 3 },
  { code: "EGEE 110", title: "Safety Science for the Rest of Your Life", credits: 3 },
  { code: "EMSC 101", title: "Resource Wars", credits: 3 },
  { code: "EMSC 150", title: "Out of the Fiery Furnace", credits: 3 },
  { code: "ENT 202N", title: "The Insect Connection", credits: 3 },
  { code: "ENT 222N", title: "Honey Bees and Humans", credits: 3 },
  { code: "ENT 313", title: "Introduction to Entomology", credits: 2 },
  { code: "ENT 314", title: "Management of Insect Pests of Ornamentals", credits: 1, note: "Prereq" },
  { code: "ENT 410", title: "Insect Structure & Function", credits: 3, note: "Prereq" },
  { code: "ENT 432", title: "Insect Biodiversity & Evolution", credits: 4, note: "Prereq" },
  { code: "FOR 203", title: "Field Dendrology", credits: 2, note: "Prereq" },
  { code: "FOR 204", title: "Dendrology", credits: 2, note: "Prereq" },
  { code: "FOR 301 / HORT 301", title: "Principles of Arboriculture", credits: 3 },
  { code: "FOR 470", title: "Watershed Management", credits: 3, note: "Prereq" },
  { code: "FOR 471", title: "Watershed Management Laboratory", credits: 1, note: "Prereq" },
  { code: "GEOG 1N", title: "Global Parks & Sustainability", credits: 3 },
  { code: "GEOG 431", title: "Geography of Water Resources", credits: 3, note: "Prereq" },
  { code: "GEOSC 1", title: "Physical Geology", credits: 3 },
  { code: "GEOSC 10", title: "Geology of the National Parks", credits: 3 },
  { code: "GEOSC 20", title: "Planet Earth", credits: 3 },
  { code: "GEOSC 21", title: "Earth & Life: Origin & Evolution", credits: 3 },
  { code: "GEOSC 40", title: "The Sea Around Us", credits: 3 },
  { code: "HORT 101", title: "Horticultural Science", credits: 3, note: "Cannot be used here if used as a major requirement" },
  { code: "HORT 131", title: "Herbaceous Perennial and Annual Identification", credits: 3, note: "Prereq" },
  { code: "HORT 137", title: "Ornamental Plant Materials (Trees)", credits: 3, note: "Prereq" },
  { code: "HORT 138", title: "Ornamental Plant Materials (Shrubs)", credits: 3, note: "Prereq" },
  { code: "HORT 150N", title: "Plants in the Human Context", credits: 3 },
  { code: "HORT 169N", title: "Fundamentals of Home Landscaping", credits: 3 },
  { code: "HORT 201", title: "Applied Arboriculture", credits: 2 },
  { code: "HORT 202", title: "Plant Propagation", credits: 3 },
  { code: "HORT 301", title: "Principles of Arboriculture", credits: 3, note: "Prereq" },
  { code: "HORT 315", title: "Environmental Effects on Horticultural Crops", credits: 3, note: "Prereq" },
  { code: "HORT 352", title: "Flower Arranging", credits: 2 },
  { code: "HORT 407", title: "Plant Breeding", credits: 3 },
  { code: "HORT 408", title: "Landscape Plant Establishment & Maintenance", credits: 4, note: "Prereq" },
  { code: "HORT 445", title: "Plant Ecology", credits: 3, note: "Prereq" },
  { code: "HORT 451", title: "Hydroponics & Aquaponics", credits: 3, note: "Prereq" },
  { code: "INTAG 100N", title: "Introduction to International Agriculture", credits: 3 },
  { code: "LARCH 60", title: "History of Landscape Architecture", credits: 3 },
  { code: "LARCH 65", title: "Built Environment and Culture", credits: 3 },
  { code: "LNST 100", title: "Introduction to Latino/a Studies", credits: 3 },
  { code: "METEO 3", title: "Introductory Meteorology", credits: 3 },
  { code: "METEO 4", title: "Weather and Risk", credits: 3 },
  { code: "METEO 5", title: "Severe & Unusual Weather", credits: 3 },
  { code: "METEO 22", title: "The Oceans", credits: 2 },
  { code: "METEO 101", title: "Understanding Weather Forecasting", credits: 3 },
  { code: "MICRB 106", title: "Elementary Microbiology", credits: 3 },
  { code: "MICRB 107", title: "Elementary Microbiology Laboratory", credits: 1 },
  { code: "PHYS 1", title: "The Science of Physics", credits: 3 },
  { code: "PHYS 250L", title: "Introductory Physics", credits: 4, note: "Prereq" },
  { code: "PLANT 150S", title: "Be a Master Student", credits: 2 },
  { code: "PLANT 200", title: "Introduction to Agricultural Crop Growth, Form, & Function", credits: 3 },
  { code: "PLANT 220", title: "Gardening for Fun & Profit", credits: 3 },
  { code: "PLANT 240", title: "Fundamentals of Cannabis", credits: 3, note: "Prereq" },
  { code: "PPEM 120", title: "The Fungal Jungle", credits: 3 },
  { code: "PPEM 300", title: "Horticultural Crop Diseases", credits: 3 },
  { code: "PPEM 318", title: "Diseases of Forest and Shade Trees", credits: 2 },
  { code: "PPEM 405", title: "Microbe-Plant Interactions", credits: 3, note: "Prereq" },
  { code: "PPEM 454", title: "Virus Ecology", credits: 3, note: "Prereq" },
  { code: "PPEM 456", title: "The Environments & Ecologies of Microbes", credits: 3, note: "Prereq" },
  { code: "SC 120N", title: "Plants, Places & People", credits: 3 },
  { code: "SOILS 100", title: "Soil Judging", credits: 1 },
  { code: "SOILS 102", title: "Introductory Soil Science Laboratory", credits: 1, note: "Prereq" },
  { code: "SOILS 397A", title: "Chemistry in the Environment", credits: 3, note: "Prereq" },
  { code: "SOILS 401", title: "Soil Composition & Physical Properties", credits: 3, note: "Prereq" },
  { code: "SOILS 402", title: "Soil Nutrient Behavior & Management", credits: 3, note: "Prereq" },
  { code: "SOILS 403", title: "Soil Morphology Practicum", credits: 2, note: "Prereq" },
  { code: "SOILS 404", title: "Urban Soils", credits: 3, note: "Prereq" },
  { code: "SOILS 405", title: "Hydropedology", credits: 3 },
  { code: "SOILS 412W", title: "Soil Ecology", credits: 3, note: "Prereq" },
  { code: "SOILS 416", title: "Soil Genesis, Classification & Mapping", credits: 4, note: "Prereq" },
  { code: "SOILS 420", title: "Remediation of Contaminated Soils", credits: 3, note: "Prereq" },
  { code: "SOILS 422", title: "Natural Resources Conservation and Community Sustainability", credits: 3 },
  { code: "SOILS 450", title: "Environmental Geographic Information Systems", credits: 3, note: "Prereq" },
  { code: "SPAN 1", title: "Elementary Spanish I", credits: 4 },
  { code: "SPAN 2", title: "Elementary Spanish II", credits: 4, note: "Prereq" },
  { code: "SPAN 3", title: "Intermediate Spanish", credits: 4, note: "Prereq" },
  { code: "SPAN 105", title: "Spanish for Students in the Field of Agricultural Sciences", credits: 4 },
  { code: "SPAN 106", title: "Spanish for the Agricultural Industries", credits: 4, note: "Prereq" },
  { code: "SPAN 131", title: "Ibero-American Civilization", credits: 3 },
  { code: "STAT 100", title: "Statistical Concepts & Reasoning", credits: 3 },
  { code: "STAT 240", title: "Introduction to Biometry", credits: 3, note: "Only one of STAT 240 or 250 may count" },
  { code: "STAT 250", title: "Introduction to Biostatistics", credits: 3, note: "Only one of STAT 240 or 250 may count" },
  { code: "WFS 209N", title: "Wildlife & Fisheries Conservation", credits: 3, note: "Prereq" },
  { code: "WFS 300", title: "The Vertebrates", credits: 3, note: "Prereq" },
  { code: "WFS 407", title: "Ornithology", credits: 3, note: "Prereq" },
  { code: "WFS 408", title: "Mammology", credits: 3, note: "Prereq" },
  { code: "WFS 460", title: "Wildlife Behavior", credits: 3, note: "Prereq" },
];

const PROFESSIONAL_MGMT_OPTIONS: ProfessionalCourseOption[] = [
  { code: "ACCTG 211", title: "Financial and Managerial Accounting for Decision Making", credits: 4, note: "Prereq" },
  { code: "AEE 201", title: "Interpersonal Skills for Tomorrow's Leaders", credits: 3 },
  { code: "AGBM 101", title: "Economic Principles of Agribusiness Decision Making", credits: 3 },
  { code: "AGBM 102", title: "Economics of the Food System", credits: 3 },
  { code: "AGBM 106", title: "Agribusiness Problem Solving", credits: 3, note: "Cannot be used here if used as a major requirement" },
  { code: "AGBM 200", title: "Introduction to Agricultural Business Management", credits: 3 },
  { code: "AGBM 220", title: "Agribusiness Sales & Marketing", credits: 3 },
  { code: "AGBM 320", title: "Markets & Prices: Analysis & Forecasting", credits: 3, note: "Prereq" },
  { code: "AGBM 338", title: "Agribusiness in the Global Economy", credits: 3, note: "Prereq" },
  { code: "BA 100", title: "Introduction to Business", credits: 3 },
  { code: "BA 241", title: "Legal Environment of Business", credits: 2 },
  { code: "BA 242", title: "Social & Ethical Environment of Business", credits: 2 },
  { code: "BA 243", title: "Social, Legal, & Ethical Environment of Business", credits: 4, note: "Cannot receive credit with B LAW 243" },
  { code: "BA 250", title: "Problems of Small Business", credits: 3, note: "Prereq" },
  { code: "BA 301", title: "Finance", credits: 3, note: "Prereq" },
  { code: "BA 302", title: "Supply Chains", credits: 3, note: "Prereq" },
  { code: "BA 303", title: "Marketing", credits: 3, note: "Prereq" },
  { code: "BA 304", title: "Management & Organization", credits: 3, note: "Prereq" },
  { code: "B LAW 243", title: "Legal Environment of Business", credits: 3, note: "Prereq" },
  { code: "COMM 100N", title: "The Mass Media and Society", credits: 3 },
  { code: "COMM 118", title: "Introduction to Media Effects", credits: 3 },
  { code: "COMM 170", title: "Introduction to the Sports Industry", credits: 3 },
  { code: "COMM 180", title: "Survey of Electronic Media & Telecommunications", credits: 3 },
  { code: "COMM 205", title: "Gender, Diversity and the Media", credits: 3 },
  { code: "EBF 200", title: "Introduction to Energy & Earth Sciences Economics", credits: 3 },
  { code: "EBF 301", title: "Global Finance for Earth, Energy, and Materials Industries", credits: 3 },
  { code: "ECON 102", title: "Introductory Microeconomic Analysis and Policy", credits: 3 },
  { code: "ECON 104", title: "Introductory Macroeconomic Analysis and Policy", credits: 3 },
  { code: "ECON 106", title: "Statistical Foundations for Econometrics", credits: 3 },
  { code: "ECON 315", title: "Labor Economics", credits: 3, note: "Prereq" },
  { code: "FIN 108", title: "Personal Finance", credits: 3, note: "Prereq" },
  { code: "FIN 301", title: "Corporate Finance", credits: 3, note: "Cannot receive credit with BA 301" },
  { code: "IB 303", title: "International Business Operations", credits: 3, note: "Prereq" },
  { code: "INTAG 100", title: "Introduction to International Agriculture", credits: 3 },
  { code: "IST 110", title: "Information, People and Technology", credits: 3 },
  { code: "IST 210", title: "Organization of Data", credits: 4 },
  { code: "LHR 100", title: "Exploring Work & Employment", credits: 3 },
  { code: "LHR 136", title: "Race, Gender, and Employment", credits: 3 },
  { code: "LHR 201", title: "Employment Relationship: Law and Policy", credits: 3 },
  { code: "LHR 202", title: "Understanding Employee Behavior", credits: 3 },
  { code: "LHR 304", title: "Labor and Employment Relations Fundamentals", credits: 3, note: "Prereq" },
  { code: "LHR 305", title: "Human Resources Fundamentals", credits: 3, note: "Prereq" },
  { code: "LHR 400", title: "Comparative Employment Relations Systems", credits: 3, note: "Prereq" },
  { code: "LHR 401", title: "The Law of Labor-Management Relations", credits: 3, note: "Prereq" },
  { code: "LHR 403", title: "International Human Resources Studies", credits: 3, note: "Prereq" },
  { code: "MGMT 215", title: "Entrepreneurial Mindset", credits: 3 },
  { code: "MGMT 301N", title: "Basic Management Concepts", credits: 3, note: "Prereq" },
  { code: "MGMT 320", title: "Establishing Workplace Diversity and Inclusion", credits: 3 },
  { code: "MGMT 326", title: "Organizational Behavior & Design", credits: 3, note: "Prereq" },
  { code: "MGMT 341", title: "Human Resource Management", credits: 3, note: "Prereq" },
  { code: "MGMT 420", title: "Negotiation & Conflict Management", credits: 3, note: "Prereq" },
  { code: "MIS 204", title: "Introduction to Business Information Systems", credits: 3, note: "Prereq" },
  { code: "OLEAD 100", title: "Introduction to Leadership", credits: 3 },
  { code: "OLEAD 201", title: "Organizational Function and Theory for Leaders", credits: 3 },
  { code: "OLEAD 401", title: "Leadership in a Global Context", credits: 3, note: "Prereq" },
  { code: "PHIL 105", title: "Introduction to Philosophy of Law and Legal Ethics", credits: 3 },
  { code: "RPTM 120", title: "Leisure and Human Behavior", credits: 3 },
  { code: "RPTM 201", title: "Introduction to Community Recreation", credits: 3 },
  { code: "RPTM 210", title: "Introduction to Commercial Recreation & Tourism", credits: 2 },
  { code: "RPTM 220", title: "Sustainability, Society, and Well-Being", credits: 3 },
  { code: "RPTM 236", title: "Leadership & Group Dynamics in Recreation Services", credits: 3 },
  { code: "RPTM 277", title: "Recreation for Persons with Disabilities", credits: 3 },
  { code: "RPTM 300Y", title: "Tourism & Leisure Behavior", credits: 3 },
  { code: "RPTM 320", title: "Recreation Resource Planning and Management", credits: 3 },
  { code: "RPTM 410", title: "Marketing of Recreation Services", credits: 3, note: "Prereq" },
  { code: "RPTM 415", title: "Commercial Recreation Management", credits: 3, note: "Prereq" },
  { code: "RSOC 11", title: "Introductory Rural Sociology", credits: 3 },
  { code: "SCM 200", title: "Introduction to Statistics for Business", credits: 4, note: "Prereq" },
];

const initialGenEdBuckets: GenEdBucket[] = [
  { key: "GA", label: "Arts (GA)", requiredCredits: 6, bulletin: GEN_ED_URL },
  { key: "GH", label: "Humanities (GH)", requiredCredits: 6, bulletin: GEN_ED_URL },
  { key: "GS", label: "Social & Behavioral Sciences (GS)", requiredCredits: 3, bulletin: GEN_ED_URL },
  { key: "GHW", label: "Health & Wellness (GHW)", requiredCredits: 3, bulletin: GEN_ED_URL },
  { key: "INTER", label: "Inter-Domain", requiredCredits: 6, bulletin: GEN_ED_URL },
  { key: "EXP", label: "Exploration / Additional Gen Ed", requiredCredits: 9, bulletin: GEN_ED_URL },
];

const initialGenEdCourses: GenEdCourse[] = [
  { id: 1, code: "ECON 102", title: "Economic Systems", bucket: "GS", credits: 3, status: STATUS.NOT_STARTED, grade: "", countTowardTotal: true },
];

const initialAgronomyMinorCourses: MinorCourse[] = [
  { code: "AGRO 28", title: "Principles of Crop Management", credits: 3, group: "Required", minGrade: "C", uniqueOnly: false, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "SOILS 101", title: "Introductory Soil Science", credits: 3, group: "Required", minGrade: "C", uniqueOnly: false, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "AGRO 410W", title: "Physiology of Agricultural Crops", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "AGRO 423", title: "Forage Crop Management", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "AGRO 425", title: "Field Crop Management", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "AGRO 438", title: "Principles of Weed Management", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "SOILS 402", title: "Soil Nutrient Behavior and Management", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "Advisor Approved Supporting Course 1", title: "Supporting Courses and Related Areas", credits: 3, group: "Choose 5–6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
  { code: "Advisor Approved Supporting Course 2", title: "Supporting Courses and Related Areas", credits: 3, group: "Choose 5–6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.NOT_STARTED, grade: "", semester: "" },
];

function withTrackerFields<T extends { minGrade: string }>(items: readonly T[]) {
  return items.map((item) => ({
    ...item,
    status: STATUS.NOT_STARTED,
    grade: "",
    semester: "",
  }));
}

function loadState(): SavedState | null {
  if (typeof window === "undefined") return null;
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? (JSON.parse(raw) as SavedState) : null;
  } catch {
    return null;
  }
}

function percent(done: number, total: number): number {
  if (!total) return 0;
  return Math.min(100, Math.round((done / total) * 100));
}

function meetsMinGrade(grade: string, minGrade: string): boolean {
  if (!minGrade) return true;
  if (!grade) return false;
  const gradeRank = LETTER_GRADE_ORDER.indexOf(grade);
  const minRank = LETTER_GRADE_ORDER.indexOf(minGrade);
  if (gradeRank === -1 || minRank === -1) {
    return grade === minGrade;
  }
  return gradeRank <= minRank;
}

function isPassingForRequirement(course: { status: StatusValue; minGrade: string; grade: string }): boolean {
  if (course.status !== STATUS.COMPLETED) return false;
  if (!course.minGrade) return true;
  return meetsMinGrade(course.grade, course.minGrade);
}

function summarizeMinor(courses: MinorCourse[]) {
  const passed = courses.filter(isPassingForRequirement);
  const requiredDone = passed.filter((c) => c.group === "Required").reduce((sum, c) => sum + c.credits, 0);
  const additionalDone = passed.filter((c) => c.group === "Choose 6 credits").reduce((sum, c) => sum + c.credits, 0);
  const supportingDone = passed.filter((c) => c.group === "Choose 5–6 credits").reduce((sum, c) => sum + c.credits, 0);
  const uniqueCredits = passed.filter((c) => c.uniqueOnly).reduce((sum, c) => sum + c.credits, 0);
  const totalDone = Math.min(18, requiredDone + Math.min(additionalDone, 6) + Math.min(supportingDone, 6));
  const complete = requiredDone >= 6 && additionalDone >= 6 && supportingDone >= 5 && uniqueCredits >= 6;
  return { requiredDone, additionalDone, supportingDone, uniqueCredits, totalDone, complete };
}

function summarizeProfessionalSelections(selections: ProfessionalCourseSelection[]) {
  const passed = selections.filter(isPassingForRequirement);
  const credits = passed.reduce((sum, course) => sum + course.credits, 0);
  const boldedCredits = passed.filter((course) => course.countsTowardBolded).reduce((sum, course) => sum + course.credits, 0);
  return { credits, boldedCredits, passedCount: passed.length };
}

function gradeToPoints(grade: string): number | null {
  const points: Record<string, number> = {
    A: 4,
    "A-": 3.67,
    "B+": 3.33,
    B: 3,
    "B-": 2.67,
    "C+": 2.33,
    C: 2,
    D: 1,
    F: 0,
  };
  return grade in points ? points[grade] : null;
}

function calculateGpa(courses: GradePointCourse[]) {
  const valid = courses.filter((course) => gradeToPoints(course.grade) !== null && course.credits > 0);
  const totalCredits = valid.reduce((sum, course) => sum + course.credits, 0);
  if (!totalCredits) return null;
  const totalPoints = valid.reduce((sum, course) => sum + (gradeToPoints(course.grade) || 0) * course.credits, 0);
  return totalPoints / totalCredits;
}

function normalizeCourseKey(code: string) {
  return code.toLowerCase().replace(/\s+/g, " ").trim();
}

function isOptionUsedAnywhere(
  code: string,
  majorCourses: Course[],
  minorCourses: MinorCourse[],
  profAg: ProfessionalCourseSelection[],
  profMgmt: ProfessionalCourseSelection[]
) {
  const key = normalizeCourseKey(code);
  const inMajor = majorCourses.some((course) => normalizeCourseKey(course.code) === key && course.status !== STATUS.NOT_STARTED);
  const inMinor = minorCourses.some((course) => normalizeCourseKey(course.code) === key && course.status !== STATUS.NOT_STARTED);
  const inProfAg = profAg.some((course) => normalizeCourseKey(course.code) === key);
  const inProfMgmt = profMgmt.some((course) => normalizeCourseKey(course.code) === key);
  return inMajor || inMinor || inProfAg || inProfMgmt;
}

function runHelperTests() {
  console.assert(percent(6, 12) === 50, "percent should return 50 for 6/12");
  console.assert(percent(30, 18) === 100, "percent should cap at 100");
  console.assert(meetsMinGrade("B", "C") === true, "B should satisfy a C minimum");
  console.assert(meetsMinGrade("D", "C") === false, "D should not satisfy a C minimum");
  console.assert(isPassingForRequirement({ status: STATUS.COMPLETED, minGrade: "C", grade: "C" }) === true, "Completed C should pass");
  console.assert(isPassingForRequirement({ status: STATUS.IN_PROGRESS, minGrade: "C", grade: "A" }) === false, "In-progress courses should not count");
  console.assert(calculateGpa([{ credits: 3, grade: "A" }, { credits: 3, grade: "B" }]) === 3.5, "GPA helper should average correctly");
  console.assert(normalizeCourseKey("  BA   100 ") === "ba 100", "Course key normalization should collapse spaces");
  const sampleMinor = [
    { code: "A", title: "A", credits: 3, group: "Required", minGrade: "C", uniqueOnly: false, status: STATUS.COMPLETED, grade: "A", semester: "" },
    { code: "B", title: "B", credits: 3, group: "Required", minGrade: "C", uniqueOnly: false, status: STATUS.COMPLETED, grade: "B", semester: "" },
    { code: "C", title: "C", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.COMPLETED, grade: "A", semester: "" },
    { code: "D", title: "D", credits: 3, group: "Choose 6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.COMPLETED, grade: "A", semester: "" },
    { code: "E", title: "E", credits: 3, group: "Choose 5–6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.COMPLETED, grade: "A", semester: "" },
    { code: "F", title: "F", credits: 3, group: "Choose 5–6 credits", minGrade: "C", uniqueOnly: true, status: STATUS.COMPLETED, grade: "A", semester: "" },
  ] as MinorCourse[];
  const minorSummary = summarizeMinor(sampleMinor);
  console.assert(minorSummary.totalDone === 18, "Minor total should reach 18");
  console.assert(minorSummary.complete === true, "Sample minor should satisfy completion rules");
  const professionalSummary = summarizeProfessionalSelections([
    { id: 1, code: "BA 100", title: "Intro to Business", credits: 3, minGrade: "", status: STATUS.COMPLETED, grade: "", semester: "", countsTowardBolded: true, sourceGroup: "Professional Management" },
    { id: 2, code: "ECON 102", title: "Microeconomics", credits: 3, minGrade: "", status: STATUS.COMPLETED, grade: "", semester: "", countsTowardBolded: false, sourceGroup: "Professional Management" },
  ]);
  console.assert(professionalSummary.credits === 6, "Professional credits should total 6");
  console.assert(professionalSummary.boldedCredits === 3, "Bolded credits should total 3");
}

runHelperTests();

function statusIcon(status: StatusValue) {
  if (status === STATUS.COMPLETED) return <CheckCircle2 className="h-4 w-4 text-emerald-600" />;
  if (status === STATUS.IN_PROGRESS) return <AlertCircle className="h-4 w-4 text-amber-600" />;
  return <Circle className="h-4 w-4 text-slate-400" />;
}

function makeProfessionalSelection(
  option: ProfessionalCourseOption,
  sourceGroup: "Professional Agriculture" | "Professional Management"
): ProfessionalCourseSelection {
  return {
    id: Date.now() + Math.floor(Math.random() * 1000),
    code: option.code,
    title: option.title,
    credits: option.credits,
    minGrade: "",
    status: STATUS.NOT_STARTED,
    grade: "",
    semester: "",
    countsTowardBolded: sourceGroup === "Professional Management" ? PROFESSIONAL_MGMT_BOLDED_CODES.has(option.code) : false,
    note: option.note,
    sourceGroup,
  };
}

export default function PennStateTurfProgressTracker() {
  const saved = loadState();
  const [courses, setCourses] = useState<Course[]>(saved?.courses || withTrackerFields(initialCoursesBase));
  const [genEdCourses, setGenEdCourses] = useState<GenEdCourse[]>(saved?.genEdCourses || initialGenEdCourses);
  const [agronomyMinorCourses, setAgronomyMinorCourses] = useState<MinorCourse[]>(saved?.agronomyMinorCourses || initialAgronomyMinorCourses);
  const [profAgSelections, setProfAgSelections] = useState<ProfessionalCourseSelection[]>(saved?.profAgSelections || []);
  const [profMgmtSelections, setProfMgmtSelections] = useState<ProfessionalCourseSelection[]>(saved?.profMgmtSelections || []);
  const [studentName, setStudentName] = useState(saved?.studentName || "");
  const [search, setSearch] = useState("");
  const [newGenEd, setNewGenEd] = useState({ code: "", title: "", bucket: "GA", credits: 3 });
  const [selectedProfAgCode, setSelectedProfAgCode] = useState("");
  const [selectedProfMgmtCode, setSelectedProfMgmtCode] = useState("");

  useEffect(() => {
    localStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({ courses, genEdCourses, agronomyMinorCourses, profAgSelections, profMgmtSelections, studentName })
    );
  }, [courses, genEdCourses, agronomyMinorCourses, profAgSelections, profMgmtSelections, studentName]);

  const completedMajorCredits = useMemo(
    () => courses.filter(isPassingForRequirement).reduce((sum, c) => sum + c.credits, 0),
    [courses]
  );

  const inProgressDegreeCredits = useMemo(() => {
    const majorInProgress = courses.filter((course) => course.status === STATUS.IN_PROGRESS).reduce((sum, course) => sum + course.credits, 0);
    const genEdInProgress = genEdCourses
      .filter((course) => course.status === STATUS.IN_PROGRESS && course.countTowardTotal)
      .reduce((sum, course) => sum + Number(course.credits || 0), 0);
    return majorInProgress + genEdInProgress;
  }, [courses, genEdCourses]);

  const totalProgramCredits = 122;

  const completedGenEdCredits = useMemo(
    () => genEdCourses.filter((c) => c.status === STATUS.COMPLETED && c.countTowardTotal).reduce((sum, c) => sum + Number(c.credits || 0), 0),
    [genEdCourses]
  );

  const totalCompletedCredits = completedMajorCredits + completedGenEdCredits;
  const overallProjectedCredits = Math.min(totalProgramCredits, totalCompletedCredits + inProgressDegreeCredits);
  const agronomyMinorSummary = useMemo(() => summarizeMinor(agronomyMinorCourses), [agronomyMinorCourses]);
  const profAgSummary = useMemo(() => summarizeProfessionalSelections(profAgSelections), [profAgSelections]);
  const profMgmtSummary = useMemo(() => summarizeProfessionalSelections(profMgmtSelections), [profMgmtSelections]);

  const gpaValue = useMemo(() => {
    const gradeCourses: GradePointCourse[] = [
      ...courses.filter((course) => course.status === STATUS.COMPLETED).map((course) => ({ credits: course.credits, grade: course.grade })),
      ...genEdCourses.filter((course) => course.status === STATUS.COMPLETED).map((course) => ({ credits: course.credits, grade: course.grade })),
      ...agronomyMinorCourses.filter((course) => course.status === STATUS.COMPLETED).map((course) => ({ credits: course.credits, grade: course.grade })),
      ...profAgSelections.filter((course) => course.status === STATUS.COMPLETED).map((course) => ({ credits: course.credits, grade: course.grade })),
      ...profMgmtSelections.filter((course) => course.status === STATUS.COMPLETED).map((course) => ({ credits: course.credits, grade: course.grade })),
    ];
    return calculateGpa(gradeCourses);
  }, [courses, genEdCourses, agronomyMinorCourses, profAgSelections, profMgmtSelections]);

  const categorySummary = useMemo(() => {
    const grouped: Record<string, { total: number; completed: number }> = {};
    courses.forEach((course) => {
      if (!grouped[course.category]) grouped[course.category] = { total: 0, completed: 0 };
      grouped[course.category].total += course.credits;
      if (isPassingForRequirement(course)) grouped[course.category].completed += course.credits;
    });
    return grouped;
  }, [courses]);

  const genEdSummary = useMemo(() => {
    return initialGenEdBuckets.map((bucket) => {
      const completed = genEdCourses
        .filter((c) => c.bucket === bucket.key && c.status === STATUS.COMPLETED)
        .reduce((sum, c) => sum + Number(c.credits || 0), 0);
      return { ...bucket, completed };
    });
  }, [genEdCourses]);

  const filteredCourses = useMemo(() => {
    const term = search.toLowerCase().trim();
    return courses.filter((course) => {
      return (
        course.code.toLowerCase().includes(term) ||
        course.title.toLowerCase().includes(term) ||
        course.category.toLowerCase().includes(term) ||
        course.requirement.toLowerCase().includes(term)
      );
    });
  }, [courses, search]);

  const groupedFilteredCourses = useMemo(() => {
    return filteredCourses.reduce<Record<string, Course[]>>((acc, course) => {
      if (!acc[course.category]) acc[course.category] = [];
      acc[course.category].push(course);
      return acc;
    }, {});
  }, [filteredCourses]);

  const filteredProfAgOptions = useMemo(() => {
    return PROFESSIONAL_AG_OPTIONS.filter(
      (option) => !isOptionUsedAnywhere(option.code, courses, agronomyMinorCourses, profAgSelections, profMgmtSelections)
    );
  }, [courses, agronomyMinorCourses, profAgSelections, profMgmtSelections]);

  const filteredProfMgmtOptions = useMemo(() => {
    return PROFESSIONAL_MGMT_OPTIONS.filter(
      (option) => !isOptionUsedAnywhere(option.code, courses, agronomyMinorCourses, profAgSelections, profMgmtSelections)
    );
  }, [courses, agronomyMinorCourses, profAgSelections, profMgmtSelections]);

  useEffect(() => {
    if (!filteredProfAgOptions.some((option) => option.code === selectedProfAgCode)) {
      setSelectedProfAgCode(filteredProfAgOptions[0]?.code || "");
    }
  }, [filteredProfAgOptions, selectedProfAgCode]);

  useEffect(() => {
    if (!filteredProfMgmtOptions.some((option) => option.code === selectedProfMgmtCode)) {
      setSelectedProfMgmtCode(filteredProfMgmtOptions[0]?.code || "");
    }
  }, [filteredProfMgmtOptions, selectedProfMgmtCode]);

  const updateCourse = (index: number, patch: Partial<Course>) => {
    setCourses((prev) => prev.map((course, i) => (i === index ? { ...course, ...patch } : course)));
  };

  const updateAgronomyMinorCourse = (index: number, patch: Partial<MinorCourse>) => {
    setAgronomyMinorCourses((prev) => prev.map((course, i) => (i === index ? { ...course, ...patch } : course)));
  };

  const updateProfessionalSelection = (
    type: "ag" | "mgmt",
    id: number,
    patch: Partial<ProfessionalCourseSelection>
  ) => {
    const setter = type === "ag" ? setProfAgSelections : setProfMgmtSelections;
    setter((prev) => prev.map((course) => (course.id === id ? { ...course, ...patch } : course)));
  };

  const removeProfessionalSelection = (type: "ag" | "mgmt", id: number) => {
    const setter = type === "ag" ? setProfAgSelections : setProfMgmtSelections;
    setter((prev) => prev.filter((course) => course.id !== id));
  };

  const addProfessionalCourse = (type: "ag" | "mgmt") => {
    if (type === "ag") {
      const option = PROFESSIONAL_AG_OPTIONS.find((item) => item.code === selectedProfAgCode);
      if (!option) return;
      setProfAgSelections((prev) => [...prev, makeProfessionalSelection(option, "Professional Agriculture")]);
      return;
    }
    const option = PROFESSIONAL_MGMT_OPTIONS.find((item) => item.code === selectedProfMgmtCode);
    if (!option) return;
    setProfMgmtSelections((prev) => [...prev, makeProfessionalSelection(option, "Professional Management")]);
  };

  const addGenEdCourse = () => {
    if (!newGenEd.code.trim() || !newGenEd.title.trim()) return;
    setGenEdCourses((prev) => [
      ...prev,
      {
        id: Date.now(),
        code: newGenEd.code.trim(),
        title: newGenEd.title.trim(),
        bucket: newGenEd.bucket,
        credits: Number(newGenEd.credits),
        status: STATUS.NOT_STARTED,
        grade: "",
        countTowardTotal: true,
      },
    ]);
    setNewGenEd({ code: "", title: "", bucket: "GA", credits: 3 });
  };

  const updateGenEdCourse = (id: number, patch: Partial<GenEdCourse>) => {
    setGenEdCourses((prev) => prev.map((course) => (course.id === id ? { ...course, ...patch } : course)));
  };

  const deleteGenEdCourse = (id: number) => {
    setGenEdCourses((prev) => prev.filter((course) => course.id !== id));
  };

  const resetAll = () => {
    setCourses(withTrackerFields(initialCoursesBase));
    setGenEdCourses(initialGenEdCourses);
    setAgronomyMinorCourses(initialAgronomyMinorCourses);
    setProfAgSelections([]);
    setProfMgmtSelections([]);
    setStudentName("");
    localStorage.removeItem(STORAGE_KEY);
  };

  return (
    <div className="min-h-screen bg-gradient-to-b from-slate-100 via-white to-slate-100 p-4 md:p-6">
      <div className="mx-auto max-w-7xl space-y-6">
        <div className="rounded-3xl border border-slate-200 bg-white/90 p-6 shadow-sm backdrop-blur">
          <div className="flex flex-col gap-5 lg:flex-row lg:items-end lg:justify-between">
            <div className="space-y-2">
              <div className="inline-flex items-center rounded-full border border-emerald-200 bg-emerald-50 px-3 py-1 text-xs font-medium text-emerald-700">
                Penn State degree planner
              </div>
              <h1 className="text-3xl font-bold tracking-tight text-slate-900 md:text-4xl">Turfgrass Science + Agronomy Minor Tracker</h1>
              <p className="max-w-3xl text-sm leading-6 text-slate-600">
                Track major courses, Gen Eds, Professional Agriculture, Professional Management, total credits, and Agronomy minor progress in one place.
              </p>
            </div>
            <div className="flex flex-wrap gap-2">
              <Button asChild variant="outline" className="rounded-xl">
                <a href={BULLETIN_URL} target="_blank" rel="noreferrer">
                  <ExternalLink className="mr-2 h-4 w-4" />
                  Major Bulletin
                </a>
              </Button>
              <Button asChild variant="outline" className="rounded-xl">
                <a href={AGRONOMY_MINOR_URL} target="_blank" rel="noreferrer">
                  <ExternalLink className="mr-2 h-4 w-4" />
                  Agronomy Minor
                </a>
              </Button>
              <Button asChild variant="outline" className="rounded-xl">
                <a href={GEN_ED_URL} target="_blank" rel="noreferrer">
                  <ExternalLink className="mr-2 h-4 w-4" />
                  Gen Ed Bulletin
                </a>
              </Button>
              <Button variant="destructive" className="rounded-xl" onClick={resetAll}>
                <RotateCcw className="mr-2 h-4 w-4" />
                Reset
              </Button>
            </div>
          </div>
        </div>

        <Card className="rounded-3xl border-0 shadow-sm">
          <CardContent className="grid gap-4 p-6 md:grid-cols-5">
            <div className="md:col-span-2">
              <label className="mb-2 block text-sm font-medium text-slate-700">Student name</label>
              <Input className="rounded-xl" value={studentName} onChange={(e) => setStudentName(e.target.value)} placeholder="Your name" />
            </div>
            <div className="rounded-2xl bg-slate-50 p-4">
              <div className="text-sm text-slate-500">Completed credits</div>
              <div className="text-3xl font-bold text-slate-900">{totalCompletedCredits}</div>
            </div>
            <div className="rounded-2xl bg-slate-50 p-4">
              <div className="text-sm text-slate-500">Program target</div>
              <div className="text-3xl font-bold text-slate-900">{totalProgramCredits}</div>
            </div>
            <div className="rounded-2xl bg-slate-50 p-4">
              <div className="text-sm text-slate-500">Estimated GPA</div>
              <div className="text-3xl font-bold text-slate-900">{gpaValue !== null ? gpaValue.toFixed(2) : "—"}</div>
            </div>
          </CardContent>
        </Card>

        <div className="grid gap-6 xl:grid-cols-4">
          <Card className="rounded-3xl border-0 shadow-sm xl:col-span-2">
            <CardHeader>
              <CardTitle className="flex items-center gap-2"><GraduationCap className="h-5 w-5" /> Overall Degree Progress</CardTitle>
              <CardDescription>Total completed credits across major courses and counted Gen Eds. Lighter marker shows credits currently in progress.</CardDescription>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="flex items-center justify-between text-sm font-medium text-slate-700">
                <span>{totalCompletedCredits} / {totalProgramCredits} credits</span>
                <span>{percent(totalCompletedCredits, totalProgramCredits)}%</span>
              </div>
              <div className="relative">
                <Progress value={percent(totalCompletedCredits, totalProgramCredits)} />
                <div
                  className="pointer-events-none absolute left-0 top-1/2 h-3 -translate-y-1/2 border-r-2 border-slate-300/90"
                  style={{ width: `${percent(overallProjectedCredits, totalProgramCredits)}%` }}
                />
              </div>
              <div className="text-xs text-slate-500">In-progress marker: {overallProjectedCredits} projected credits including current in-progress courses.</div>
            </CardContent>
          </Card>

          <Card className="rounded-3xl border-0 shadow-sm">
            <CardHeader>
              <CardTitle className="flex items-center gap-2"><Wheat className="h-5 w-5" /> Professional Agriculture</CardTitle>
              <CardDescription>12 approved credits required.</CardDescription>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="flex items-center justify-between text-sm font-medium text-slate-700">
                <span>{profAgSummary.credits} / 12 credits</span>
                <span>{percent(profAgSummary.credits, 12)}%</span>
              </div>
              <Progress value={percent(profAgSummary.credits, 12)} />
            </CardContent>
          </Card>

          <Card className="rounded-3xl border-0 shadow-sm">
            <CardHeader>
              <CardTitle className="flex items-center gap-2"><Briefcase className="h-5 w-5" /> Professional Management</CardTitle>
              <CardDescription>15 approved credits required. Bolded-rule credits will auto-calculate only if the bolded-code set is filled in.</CardDescription>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="flex items-center justify-between text-sm font-medium text-slate-700">
                <span>{profMgmtSummary.credits} / 15 credits</span>
                <span>{percent(profMgmtSummary.credits, 15)}%</span>
              </div>
              <Progress value={percent(profMgmtSummary.credits, 15)} />
              <div className="text-sm text-slate-600">Bolded-rule credits: {profMgmtSummary.boldedCredits} / 9</div>
            </CardContent>
          </Card>
        </div>

        <div className="grid gap-6 xl:grid-cols-2">
          <Card className="rounded-3xl border-0 shadow-sm">
            <CardHeader>
              <CardTitle className="flex items-center gap-2"><Sprout className="h-5 w-5" /> Agronomy Minor</CardTitle>
              <CardDescription>Tracks the 18-credit minor separately.</CardDescription>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="space-y-1">
                <div className="flex items-center justify-between text-sm text-slate-700">
                  <span>Minor progress</span>
                  <span>{agronomyMinorSummary.totalDone}/18</span>
                </div>
                <Progress value={percent(agronomyMinorSummary.totalDone, 18)} />
              </div>
              <div className="grid grid-cols-2 gap-3 text-sm">
                <div className="rounded-2xl bg-slate-50 p-3"><div className="text-slate-500">Required</div><div className="text-lg font-semibold">{agronomyMinorSummary.requiredDone}/6</div></div>
                <div className="rounded-2xl bg-slate-50 p-3"><div className="text-slate-500">Additional</div><div className="text-lg font-semibold">{Math.min(agronomyMinorSummary.additionalDone, 6)}/6</div></div>
                <div className="rounded-2xl bg-slate-50 p-3"><div className="text-slate-500">Supporting</div><div className="text-lg font-semibold">{agronomyMinorSummary.supportingDone}/5+</div></div>
                <div className="rounded-2xl bg-slate-50 p-3"><div className="text-slate-500">Unique credits</div><div className="text-lg font-semibold">{agronomyMinorSummary.uniqueCredits}/6</div></div>
              </div>
              <div className={`rounded-2xl p-3 text-sm font-medium ${agronomyMinorSummary.complete ? "bg-emerald-50 text-emerald-700" : "bg-amber-50 text-amber-700"}`}>
                {agronomyMinorSummary.complete ? "Minor requirements currently satisfied" : "Still need required, additional, supporting, or unique minor credits"}
              </div>
            </CardContent>
          </Card>

          <Card className="rounded-3xl border-0 shadow-sm">
            <CardHeader>
              <CardTitle>Major Progress</CardTitle>
              <CardDescription>Credits counting toward major-side requirements.</CardDescription>
            </CardHeader>
            <CardContent className="space-y-4">
              {Object.entries(categorySummary).map(([category, data]) => (
                <div key={category} className="space-y-1">
                  <div className="flex items-center justify-between text-sm text-slate-700">
                    <span>{category}</span>
                    <span>{data.completed}/{data.total}</span>
                  </div>
                  <Progress value={percent(data.completed, data.total)} />
                </div>
              ))}
            </CardContent>
          </Card>
        </div>

        <Tabs defaultValue="major" className="space-y-4">
          <TabsList className="h-auto flex-wrap rounded-2xl bg-white p-1 shadow-sm">
            <TabsTrigger value="major" className="rounded-xl">Major Courses</TabsTrigger>
            <TabsTrigger value="professional" className="rounded-xl">Professional Req</TabsTrigger>
            <TabsTrigger value="minor" className="rounded-xl">Agronomy Minor</TabsTrigger>
            <TabsTrigger value="gened" className="rounded-xl">Gen Ed Tracker</TabsTrigger>
            <TabsTrigger value="summary" className="rounded-xl">Summary</TabsTrigger>
          </TabsList>

          <TabsContent value="major">
            <Card className="rounded-3xl border-0 shadow-sm">
              <CardHeader>
                <CardTitle className="flex items-center gap-2"><BookOpen className="h-5 w-5" /> Major Courses</CardTitle>
                <CardDescription>
                  Supporting-course sections have been removed from the major requirements. PLANT 150S stays in major as required.
                </CardDescription>
              </CardHeader>
              <CardContent className="space-y-4">
                <Input className="rounded-xl" placeholder="Search by course code, title, category, or requirement" value={search} onChange={(e) => setSearch(e.target.value)} />
                <div className="space-y-6">
                  {Object.entries(groupedFilteredCourses).map(([groupName, groupCourses]) => (
                    <div key={groupName} className="space-y-3">
                      <div className="sticky top-0 z-10 rounded-2xl bg-slate-100 px-4 py-2 text-sm font-semibold text-slate-700">{groupName}</div>
                      {groupCourses.map((course) => {
                        const index = courses.findIndex((c) => c.code === course.code && c.title === course.title);
                        return (
                          <div key={`${course.code}-${course.title}`} className="grid gap-3 rounded-2xl border border-slate-200 bg-white p-4 md:grid-cols-[2fr_120px_120px_130px_1fr_40px] md:items-center">
                            <div>
                              <div className="flex items-center gap-2 text-sm font-semibold">
                                {statusIcon(course.status)}
                                <span>{course.code}</span>
                                <Badge variant="secondary">{course.credits} cr</Badge>
                              </div>
                              <div className="text-sm text-slate-600">{course.title}</div>
                              <div className="mt-1 flex flex-wrap gap-2 text-xs text-slate-500">
                                <span>{course.category}</span>
                                <span>•</span>
                                <span>{course.requirement}</span>
                                {course.minGrade ? <><span>•</span><span>{course.minGrade} or better</span></> : null}
                              </div>
                            </div>

                            <Select value={course.status} onValueChange={(value) => updateCourse(index, { status: value as StatusValue })}>
                              <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                              <SelectContent>
                                {Object.values(STATUS).map((status) => <SelectItem key={status} value={status}>{status}</SelectItem>)}
                              </SelectContent>
                            </Select>

                            <Select value={course.grade || "none"} onValueChange={(value) => updateCourse(index, { grade: value === "none" ? "" : value })}>
                              <SelectTrigger className="rounded-xl"><SelectValue placeholder="Grade" /></SelectTrigger>
                              <SelectContent>
                                <SelectItem value="none">No grade</SelectItem>
                                {GRADES.map((grade) => <SelectItem key={grade} value={grade}>{grade}</SelectItem>)}
                              </SelectContent>
                            </Select>

                            <Input className="rounded-xl" placeholder="Semester" value={course.semester || ""} onChange={(e) => updateCourse(index, { semester: e.target.value })} />

                            <div className="text-sm">
                              {isPassingForRequirement(course) ? (
                                <span className="font-medium text-emerald-700">Counts toward requirement</span>
                              ) : course.status === STATUS.COMPLETED && course.minGrade && course.grade && !isPassingForRequirement(course) ? (
                                <span className="font-medium text-amber-700">Completed, but below required grade</span>
                              ) : (
                                <span className="text-slate-500">Not yet counted</span>
                              )}
                            </div>

                            <Button asChild size="icon" variant="ghost">
                              <a href={course.bulletin} target="_blank" rel="noreferrer" title="Open bulletin">
                                <ExternalLink className="h-4 w-4" />
                              </a>
                            </Button>
                          </div>
                        );
                      })}
                    </div>
                  ))}
                </div>
              </CardContent>
            </Card>
          </TabsContent>

          <TabsContent value="professional">
            <div className="grid gap-6 xl:grid-cols-2">
              <Card className="rounded-3xl border-0 shadow-sm">
                <CardHeader>
                  <CardTitle className="flex items-center gap-2"><Wheat className="h-5 w-5" /> Professional Agriculture</CardTitle>
                  <CardDescription>12 completed credits from the approved list. Select a course from the dropdown and add it below.</CardDescription>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-[1fr_auto]">
                    <Select value={selectedProfAgCode || undefined} onValueChange={setSelectedProfAgCode}>
                      <SelectTrigger className="rounded-xl"><SelectValue placeholder="Select a course" /></SelectTrigger>
                      <SelectContent>
                        {filteredProfAgOptions.map((option) => (
                          <SelectItem key={option.code} value={option.code}>{option.code} • {option.title} ({option.credits})</SelectItem>
                        ))}
                      </SelectContent>
                    </Select>
                    <Button className="rounded-xl" onClick={() => addProfessionalCourse("ag")} disabled={!selectedProfAgCode}>Add</Button>
                  </div>

                  <div className="space-y-3">
                    {profAgSelections.length === 0 ? <div className="rounded-2xl border border-dashed p-6 text-sm text-slate-500">No Professional Agriculture courses selected yet.</div> : null}
                    {profAgSelections.map((course) => (
                      <div key={course.id} className="grid gap-3 rounded-2xl border border-slate-200 bg-white p-4 md:grid-cols-[2fr_120px_120px_130px_90px] md:items-center">
                        <div>
                          <div className="flex items-center gap-2 text-sm font-semibold">
                            {statusIcon(course.status)}
                            <span>{course.code}</span>
                            <Badge variant="secondary">{course.credits} cr</Badge>
                          </div>
                          <div className="text-sm text-slate-600">{course.title}</div>
                          {course.note ? <div className="mt-1 text-xs text-slate-500">{course.note}</div> : null}
                        </div>

                        <Select value={course.status} onValueChange={(value) => updateProfessionalSelection("ag", course.id, { status: value as StatusValue })}>
                          <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                          <SelectContent>
                            {Object.values(STATUS).map((status) => <SelectItem key={status} value={status}>{status}</SelectItem>)}
                          </SelectContent>
                        </Select>

                        <Select value={course.grade || "none"} onValueChange={(value) => updateProfessionalSelection("ag", course.id, { grade: value === "none" ? "" : value })}>
                          <SelectTrigger className="rounded-xl"><SelectValue placeholder="Grade" /></SelectTrigger>
                          <SelectContent>
                            <SelectItem value="none">No grade</SelectItem>
                            {GRADES.map((grade) => <SelectItem key={grade} value={grade}>{grade}</SelectItem>)}
                          </SelectContent>
                        </Select>

                        <Input className="rounded-xl" placeholder="Semester" value={course.semester || ""} onChange={(e) => updateProfessionalSelection("ag", course.id, { semester: e.target.value })} />

                        <Button variant="outline" className="rounded-xl" onClick={() => removeProfessionalSelection("ag", course.id)}>Remove</Button>
                      </div>
                    ))}
                  </div>
                </CardContent>
              </Card>

              <Card className="rounded-3xl border-0 shadow-sm">
                <CardHeader>
                  <CardTitle className="flex items-center gap-2"><Briefcase className="h-5 w-5" /> Professional Management</CardTitle>
                  <CardDescription>15 completed credits required. Dropdown only, with overlap prevention across major, minor, and professional sections.</CardDescription>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-[1fr_auto]">
                    <Select value={selectedProfMgmtCode || undefined} onValueChange={setSelectedProfMgmtCode}>
                      <SelectTrigger className="rounded-xl"><SelectValue placeholder="Select a course" /></SelectTrigger>
                      <SelectContent>
                        {filteredProfMgmtOptions.map((option) => (
                          <SelectItem key={option.code} value={option.code}>{option.code} • {option.title} ({option.credits})</SelectItem>
                        ))}
                      </SelectContent>
                    </Select>
                    <Button className="rounded-xl" onClick={() => addProfessionalCourse("mgmt")} disabled={!selectedProfMgmtCode}>Add</Button>
                  </div>

                  <div className="space-y-3">
                    {profMgmtSelections.length === 0 ? <div className="rounded-2xl border border-dashed p-6 text-sm text-slate-500">No Professional Management courses selected yet.</div> : null}
                    {profMgmtSelections.map((course) => (
                      <div key={course.id} className="rounded-2xl border border-slate-200 bg-white p-4">
                        <div className="grid gap-3 md:grid-cols-[2fr_120px_120px_130px_90px] md:items-center">
                          <div>
                            <div className="flex items-center gap-2 text-sm font-semibold">
                              {statusIcon(course.status)}
                              <span>{course.code}</span>
                              <Badge variant="secondary">{course.credits} cr</Badge>
                              {course.countsTowardBolded ? <Badge className="bg-amber-50 text-amber-700 hover:bg-amber-50">Bolded-rule course</Badge> : null}
                            </div>
                            <div className="text-sm text-slate-600">{course.title}</div>
                            {course.note ? <div className="mt-1 text-xs text-slate-500">{course.note}</div> : null}
                          </div>

                          <Select value={course.status} onValueChange={(value) => updateProfessionalSelection("mgmt", course.id, { status: value as StatusValue })}>
                            <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                            <SelectContent>
                              {Object.values(STATUS).map((status) => <SelectItem key={status} value={status}>{status}</SelectItem>)}
                            </SelectContent>
                          </Select>

                          <Select value={course.grade || "none"} onValueChange={(value) => updateProfessionalSelection("mgmt", course.id, { grade: value === "none" ? "" : value })}>
                            <SelectTrigger className="rounded-xl"><SelectValue placeholder="Grade" /></SelectTrigger>
                            <SelectContent>
                              <SelectItem value="none">No grade</SelectItem>
                              {GRADES.map((grade) => <SelectItem key={grade} value={grade}>{grade}</SelectItem>)}
                            </SelectContent>
                          </Select>

                          <Input className="rounded-xl" placeholder="Semester" value={course.semester || ""} onChange={(e) => updateProfessionalSelection("mgmt", course.id, { semester: e.target.value })} />

                          <Button variant="outline" className="rounded-xl" onClick={() => removeProfessionalSelection("mgmt", course.id)}>Remove</Button>
                        </div>
                        <div className="mt-3 flex items-center gap-2 text-sm text-slate-600">
                          <Checkbox checked={!!course.countsTowardBolded} onCheckedChange={(checked) => updateProfessionalSelection("mgmt", course.id, { countsTowardBolded: !!checked })} />
                          <span>Counts toward bolded 9-credit rule</span>
                        </div>
                      </div>
                    ))}
                  </div>
                </CardContent>
              </Card>
            </div>
          </TabsContent>

          <TabsContent value="minor">
            <Card className="rounded-3xl border-0 shadow-sm">
              <CardHeader>
                <CardTitle>Agronomy Minor Tracker</CardTitle>
                <CardDescription>Current bulletin: 18 credits total, C or better in all minor courses, and at least 6 credits unique from your major.</CardDescription>
              </CardHeader>
              <CardContent className="space-y-3">
                {agronomyMinorCourses.map((course, index) => (
                  <div key={course.code} className="grid gap-3 rounded-2xl border border-slate-200 bg-white p-4 md:grid-cols-[2fr_160px_120px_130px_1fr] md:items-center">
                    <div>
                      <div className="flex flex-wrap items-center gap-2 text-sm font-semibold text-slate-900">
                        {statusIcon(course.status)}
                        <span>{course.code}</span>
                        <Badge variant="secondary">{course.credits} cr</Badge>
                        <Badge variant="outline">{course.group}</Badge>
                        {course.uniqueOnly ? <Badge className="bg-emerald-50 text-emerald-700 hover:bg-emerald-50">Unique from major</Badge> : null}
                      </div>
                      <div className="mt-1 text-sm text-slate-600">{course.title}</div>
                    </div>

                    <Select value={course.status} onValueChange={(value) => updateAgronomyMinorCourse(index, { status: value as StatusValue })}>
                      <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                      <SelectContent>
                        {Object.values(STATUS).map((status) => <SelectItem key={status} value={status}>{status}</SelectItem>)}
                      </SelectContent>
                    </Select>

                    <Select value={course.grade || "none"} onValueChange={(value) => updateAgronomyMinorCourse(index, { grade: value === "none" ? "" : value })}>
                      <SelectTrigger className="rounded-xl"><SelectValue placeholder="Grade" /></SelectTrigger>
                      <SelectContent>
                        <SelectItem value="none">No grade</SelectItem>
                        {GRADES.map((grade) => <SelectItem key={grade} value={grade}>{grade}</SelectItem>)}
                      </SelectContent>
                    </Select>

                    <Input className="rounded-xl" placeholder="Semester" value={course.semester || ""} onChange={(e) => updateAgronomyMinorCourse(index, { semester: e.target.value })} />

                    <div className="text-sm text-slate-600">{course.minGrade} or better required</div>
                  </div>
                ))}
                <div className="flex justify-end">
                  <Button asChild variant="outline" className="rounded-xl">
                    <a href={AGRONOMY_MINOR_URL} target="_blank" rel="noreferrer">
                      <ExternalLink className="mr-2 h-4 w-4" />
                      Open Agronomy Minor Bulletin
                    </a>
                  </Button>
                </div>
              </CardContent>
            </Card>
          </TabsContent>

          <TabsContent value="gened">
            <div className="grid gap-6 lg:grid-cols-3">
              <Card className="rounded-2xl shadow-sm lg:col-span-2">
                <CardHeader>
                  <CardTitle>Custom Gen Ed Courses</CardTitle>
                  <CardDescription>Add the Gen Ed classes you have taken or plan to take, then mark them complete with grades.</CardDescription>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-4">
                    <Input className="rounded-xl" placeholder="Course code" value={newGenEd.code} onChange={(e) => setNewGenEd((p) => ({ ...p, code: e.target.value }))} />
                    <Input className="rounded-xl" placeholder="Course title" value={newGenEd.title} onChange={(e) => setNewGenEd((p) => ({ ...p, title: e.target.value }))} />
                    <Select value={newGenEd.bucket} onValueChange={(value) => setNewGenEd((p) => ({ ...p, bucket: value }))}>
                      <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                      <SelectContent>
                        {initialGenEdBuckets.map((bucket) => <SelectItem key={bucket.key} value={bucket.key}>{bucket.label}</SelectItem>)}
                      </SelectContent>
                    </Select>
                    <div className="flex gap-2">
                      <Input className="rounded-xl" type="number" min="0" step="0.5" value={newGenEd.credits} onChange={(e) => setNewGenEd((p) => ({ ...p, credits: Number(e.target.value) || 0 }))} />
                      <Button onClick={addGenEdCourse}>Add</Button>
                    </div>
                  </div>

                  <div className="space-y-3">
                    {genEdCourses.map((course) => (
                      <div key={course.id} className="grid gap-3 rounded-2xl border bg-white p-4 md:grid-cols-[2fr_140px_110px_140px_1fr_80px] md:items-center">
                        <div>
                          <div className="font-semibold">{course.code}</div>
                          <div className="text-sm text-slate-600">{course.title}</div>
                        </div>

                        <Select value={course.bucket} onValueChange={(value) => updateGenEdCourse(course.id, { bucket: value })}>
                          <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                          <SelectContent>
                            {initialGenEdBuckets.map((bucket) => <SelectItem key={bucket.key} value={bucket.key}>{bucket.label}</SelectItem>)}
                          </SelectContent>
                        </Select>

                        <Input className="rounded-xl" type="number" min="0" step="0.5" value={course.credits} onChange={(e) => updateGenEdCourse(course.id, { credits: Number(e.target.value) || 0 })} />

                        <Select value={course.status} onValueChange={(value) => updateGenEdCourse(course.id, { status: value as StatusValue })}>
                          <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                          <SelectContent>
                            {Object.values(STATUS).map((status) => <SelectItem key={status} value={status}>{status}</SelectItem>)}
                          </SelectContent>
                        </Select>

                        <div className="flex items-center gap-3">
                          <Select value={course.grade || "none"} onValueChange={(value) => updateGenEdCourse(course.id, { grade: value === "none" ? "" : value })}>
                            <SelectTrigger className="rounded-xl"><SelectValue placeholder="Grade" /></SelectTrigger>
                            <SelectContent>
                              <SelectItem value="none">No grade</SelectItem>
                              {GRADES.map((grade) => <SelectItem key={grade} value={grade}>{grade}</SelectItem>)}
                            </SelectContent>
                          </Select>
                          <div className="flex items-center gap-2 text-xs text-slate-600">
                            <Checkbox checked={course.countTowardTotal} onCheckedChange={(checked) => updateGenEdCourse(course.id, { countTowardTotal: !!checked })} />
                            <span>Count credits</span>
                          </div>
                        </div>

                        <Button variant="outline" onClick={() => deleteGenEdCourse(course.id)}>Delete</Button>
                      </div>
                    ))}
                  </div>
                </CardContent>
              </Card>

              <Card className="rounded-3xl border-0 shadow-sm">
                <CardHeader>
                  <CardTitle>Gen Ed Progress</CardTitle>
                  <CardDescription>Tracks credits by General Education bucket.</CardDescription>
                </CardHeader>
                <CardContent className="space-y-4">
                  {genEdSummary.map((bucket) => (
                    <div key={bucket.key} className="space-y-2">
                      <div className="flex items-center justify-between text-sm">
                        <a href={bucket.bulletin} target="_blank" rel="noreferrer" className="font-medium hover:underline">{bucket.label}</a>
                        <span>{bucket.completed}/{bucket.requiredCredits}</span>
                      </div>
                      <Progress value={percent(bucket.completed, bucket.requiredCredits)} />
                    </div>
                  ))}
                </CardContent>
              </Card>
            </div>
          </TabsContent>

          <TabsContent value="summary">
            <div className="grid gap-6 lg:grid-cols-2">
              <Card className="rounded-3xl border-0 shadow-sm">
                <CardHeader>
                  <CardTitle>Completed Major Courses</CardTitle>
                  <CardDescription>Courses currently counting toward your degree requirements.</CardDescription>
                </CardHeader>
                <CardContent className="space-y-2 text-sm">
                  {courses.filter(isPassingForRequirement).map((course) => (
                    <div key={`${course.code}-${course.title}`} className="flex items-center justify-between rounded-xl border p-3">
                      <div>
                        <div className="font-medium">{course.code}</div>
                        <div className="text-slate-500">{course.title}</div>
                      </div>
                      <div className="text-right">
                        <div>{course.credits} cr</div>
                        <div className="text-slate-500">{course.grade || "—"}</div>
                      </div>
                    </div>
                  ))}
                </CardContent>
              </Card>

              <Card className="rounded-3xl border-0 shadow-sm">
                <CardHeader>
                  <CardTitle>Still Left To Take</CardTitle>
                  <CardDescription>Anything not completed yet or not counting due to grade requirements.</CardDescription>
                </CardHeader>
                <CardContent className="space-y-2 text-sm">
                  {courses.filter((course) => !isPassingForRequirement(course)).map((course) => (
                    <div key={`${course.code}-${course.title}`} className="flex items-center justify-between rounded-xl border p-3">
                      <div>
                        <div className="font-medium">{course.code}</div>
                        <div className="text-slate-500">{course.title}</div>
                      </div>
                      <div className="text-right text-slate-500">{course.credits} cr</div>
                    </div>
                  ))}
                </CardContent>
              </Card>
            </div>
          </TabsContent>
        </Tabs>
      </div>
    </div>
  );
}
