import React, { useState, useEffect } from 'react';
import { 
  Phone, 
  Mail, 
  MapPin, 
  Clock, 
  Menu, 
  X, 
  ChevronRight, 
  Star, 
  Award, 
  Users, 
  Building2, 
  Stethoscope, 
  Calendar,
  CheckCircle2,
  Facebook,
  Instagram,
  Twitter,
  ArrowRight
} from 'lucide-react';
import { motion, AnimatePresence } from 'framer-motion';

// Constants
const PHONE_NUMBER = "+923006428791";
const WHATSAPP_NUMBER = "923006428791";
const ADDRESS = "Gondlanwala Rd, Mohalla Raitanwala Krishan Nagar, Gujranwala, 52250";

const OPENING_HOURS = [
  { day: "Sunday", time: "11 am – 3:30 pm | 7 – 10:30 pm" },
  { day: "Monday", time: "11 am – 3:30 pm | 7 – 10:30 pm" },
  { day: "Tuesday", time: "11 am – 3:30 pm | 7 – 10:30 pm" },
  { day: "Wednesday", time: "11 am – 3:30 pm | 7 – 10:30 pm" },
  { day: "Thursday", time: "11 am – 3:30 pm | 7 – 10:30 pm" },
  { day: "Friday", time: "Closed" },
  { day: "Saturday", time: "11 am – 3:30 pm | 7 – 10:30 pm" },
];

const SERVICES = [
  {
    title: "General Dentistry",
    desc: "Comprehensive checkups, cleaning, and preventative care for all ages.",
    icon: <Stethoscope className="w-8 h-8" />,
  },
  {
    title: "Cosmetic Dentistry",
    desc: "Teeth whitening, veneers, and smile makeovers to boost your confidence.",
    icon: <Star className="w-8 h-8" />,
  },
  {
    title: "Dental Implants",
    desc: "Permanent solutions for missing teeth using the latest titanium technology.",
    icon: <Award className="w-8 h-8" />,
  },
  {
    title: "Orthodontics",
    desc: "Braces and aligners to straighten your teeth and perfect your bite.",
    icon: <CheckCircle2 className="w-8 h-8" />,
  }
];

// Components
const Navbar = () => {
  const [isOpen, setIsOpen] = useState(false);
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 50);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  return (
    <nav className={`fixed w-full z-50 transition-all duration-300 ${scrolled ? 'bg-white shadow-md py-2' : 'bg-transparent py-4 text-white'}`}>
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between items-center">
          <div className="flex items-center">
            <span className={`text-2xl font-bold ${scrolled ? 'text-blue-600' : 'text-white'}`}>الٓمٓ Dental Care</span>
          </div>
          <div className="hidden md:flex items-center space-x-8">
            {['Home', 'About', 'Services', 'Contact'].map((item) => (
              <a key={item} href={`#${item.toLowerCase()}`} className={`font-medium hover:text-blue-400 transition-colors ${scrolled ? 'text-gray-700' : 'text-white'}`}>
                {item}
              </a>
            ))}
            <a href={`tel:${PHONE_NUMBER}`} className="bg-blue-600 text-white px-6 py-2 rounded-full font-semibold hover:bg-blue-700 transition-all transform hover:scale-105">
              Call Now
            </a>
          </div>
          <div className="md:hidden">
            <button onClick={() => setIsOpen(!isOpen)} className={scrolled ? 'text-gray-700' : 'text-white'}>
              {isOpen ? <X size={28} /> : <Menu size={28} />}
            </button>
          </div>
        </div>
      </div>
      {/* Mobile Menu */}
      <AnimatePresence>
        {isOpen && (
          <motion.div 
            initial={{ opacity: 0, height: 0 }}
            animate={{ opacity: 1, height: 'auto' }}
            exit={{ opacity: 0, height: 0 }}
            className="md:hidden bg-white text-gray-800"
          >
            <div className="px-4 pt-2 pb-6 space-y-1 border-t">
              {['Home', 'About', 'Services', 'Contact'].map((item) => (
                <a key={item} href={`#${item.toLowerCase()}`} onClick={() => setIsOpen(false)} className="block px-3 py-4 text-base font-medium border-b">
                  {item}
                </a>
              ))}
              <div className="pt-4">
                <a href={`tel:${PHONE_NUMBER}`} className="block w-full text-center bg-blue-600 text-white py-3 rounded-lg font-bold">
                  {PHONE_NUMBER}
                </a>
              </div>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </nav>
  );
};

const Hero = () => {
  return (
    <section id="home" className="relative h-screen flex items-center overflow-hidden">
      <div className="absolute inset-0 z-0">
        <img 
          src="https://iili.io/qfPD1rg.md.jpg" 
          alt="Dental Clinic" 
          className="w-full h-full object-cover"
        />
        <div className="absolute inset-0 bg-blue-900/40"></div>
      </div>
      
      <div className="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-20">
        <motion.div 
          initial={{ x: -100, opacity: 0 }}
          animate={{ x: 0, opacity: 1 }}
          transition={{ duration: 0.8 }}
          className="max-w-2xl text-white"
        >
          <h1 className="text-5xl md:text-7xl font-bold leading-tight mb-6">
            Pakistan's Best Quality Treatment
          </h1>
          <p className="text-xl mb-8 opacity-90">
            Experience top-tier dental care with our expert team. We provide advanced oral healthcare solutions in Gujranwala with over 25 years of excellence.
          </p>
          <div className="flex flex-col sm:flex-row gap-4">
            <a href="#appointment" className="bg-blue-600 hover:bg-blue-700 text-white px-8 py-4 rounded-full text-lg font-bold transition-all transform hover:scale-105 shadow-lg flex items-center justify-center">
              Book Appointment <ArrowRight className="ml-2 w-5 h-5" />
            </a>
            <a href="#services" className="bg-white hover:bg-gray-100 text-blue-900 px-8 py-4 rounded-full text-lg font-bold transition-all transform hover:scale-105 shadow-lg text-center">
              Our Services
            </a>
          </div>
        </motion.div>
      </div>

      <div className="absolute bottom-10 right-10 hidden lg:block">
        <motion.div 
          initial={{ y: 50, opacity: 0 }}
          animate={{ y: 0, opacity: 1 }}
          transition={{ delay: 0.5 }}
          className="bg-white p-6 rounded-2xl shadow-2xl border-l-4 border-blue-600 max-w-xs"
        >
          <div className="flex items-center mb-4">
            <div className="bg-blue-100 p-3 rounded-full mr-4 text-blue-600">
              <Phone size={24} />
            </div>
            <div>
              <p className="text-sm text-gray-500">Emergency Call</p>
              <p className="font-bold text-lg">{PHONE_NUMBER}</p>
            </div>
          </div>
          <div className="border-t pt-4">
            <p className="text-sm text-gray-500 mb-2">Next Available slot:</p>
            <p className="font-semibold text-green-600">Today, 11:00 AM</p>
          </div>
        </motion.div>
      </div>
    </section>
  );
};

const HighQualitySection = () => {
  return (
    <section className="py-20 bg-gray-50">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex flex-col lg:flex-row items-center gap-12">
          <motion.div 
            initial={{ opacity: 0, scale: 0.9 }}
            whileInView={{ opacity: 1, scale: 1 }}
            className="flex-1"
          >
            <img 
              src="https://iili.io/qq0dW5g.md.jpg" 
              alt="High Quality Treatment" 
              className="rounded-2xl shadow-2xl w-full object-cover aspect-video"
            />
          </motion.div>
          <motion.div 
            initial={{ opacity: 0, x: 50 }}
            whileInView={{ opacity: 1, x: 0 }}
            className="flex-1"
          >
            <h2 className="text-4xl font-bold text-gray-900 mb-6">High Quality Dental Treatment</h2>
            <p className="text-lg text-gray-600 mb-8">
              At الٓمٓ Dental Care, we utilize state-of-the-art technology and modern dental techniques to ensure every patient receives the best possible outcomes. From digital imaging to painless procedures, quality is at the heart of everything we do.
            </p>
            <ul className="space-y-4">
              {[
                "Advanced Diagnostic Tools",
                "Sterilized Environment",
                "Painless Treatment Options",
                "Expert Post-Procedure Care"
              ].map((item, idx) => (
                <li key={idx} className="flex items-center text-gray-800 font-medium">
                  <CheckCircle2 className="text-blue-600 mr-3 w-6 h-6" />
                  {item}
                </li>
              ))}
            </ul>
          </motion.div>
        </div>
      </div>
    </section>
  );
};

const About = () => {
  return (
    <section id="about" className="py-20 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid lg:grid-cols-2 gap-16 items-center">
          <motion.div 
            initial={{ opacity: 0, x: -50 }}
            whileInView={{ opacity: 1, x: 0 }}
          >
            <h4 className="text-blue-600 font-bold tracking-widest uppercase mb-2">Who We Are</h4>
            <h2 className="text-4xl font-bold text-gray-900 mb-6 leading-tight">
              The Milestone in Excellent Health Care
            </h2>
            <p className="text-gray-600 mb-8 text-lg">
              Dr. Aslam Sheikh leads الٓمٓ Dental Care with over 25 years of professional experience in the field of dentistry. We are committed to building a healthy environment and providing excellence in healthcare to every patient who walks through our doors in Gujranwala.
            </p>
            <div className="grid grid-cols-2 gap-6 mb-10">
              <div className="flex items-start">
                <div className="bg-blue-50 p-2 rounded-lg mr-4">
                  <CheckCircle2 className="text-blue-600" />
                </div>
                <div>
                  <h4 className="font-bold">Routine Care</h4>
                  <p className="text-sm text-gray-500">Consistent dental monitoring</p>
                </div>
              </div>
              <div className="flex items-start">
                <div className="bg-blue-50 p-2 rounded-lg mr-4">
                  <CheckCircle2 className="text-blue-600" />
                </div>
                <div>
                  <h4 className="font-bold">Medical Care</h4>
                  <p className="text-sm text-gray-500">Expert medical interventions</p>
                </div>
              </div>
            </div>
            <div className="flex items-center p-4 bg-blue-50 rounded-xl border-l-4 border-blue-600">
              <div className="mr-4">
                <img src="https://iili.io/qfPtJAQ.md.jpg" alt="Dr. Aslam" className="w-16 h-16 rounded-full object-cover border-2 border-white shadow" />
              </div>
              <div>
                <h5 className="font-bold text-gray-900">Dr. Aslam Sheikh</h5>
                <p className="text-blue-600 text-sm">Lead Dentist - 25 Years Experience</p>
              </div>
            </div>
          </motion.div>

          <motion.div 
            initial={{ opacity: 0, x: 50 }}
            whileInView={{ opacity: 1, x: 0 }}
            className="relative"
          >
            <img 
              src="https://iili.io/qfPtJAQ.md.jpg" 
              alt="Dr. Aslam Sheikh" 
              className="rounded-3xl shadow-2xl w-full object-cover aspect-[4/5]"
            />
            <div className="absolute -bottom-8 -left-8 bg-blue-600 text-white p-8 rounded-2xl shadow-xl hidden md:block">
              <p className="text-5xl font-bold mb-1">25+</p>
              <p className="text-sm uppercase tracking-wider font-semibold">Years of Experience</p>
            </div>
          </motion.div>
        </div>
      </div>
    </section>
  );
};

const Services = () => {
  return (
    <section id="services" className="py-20 bg-blue-50">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h4 className="text-blue-600 font-bold tracking-widest uppercase mb-2">What We Offer</h4>
        <h2 className="text-4xl font-bold text-gray-900 mb-12">Our Specialized Services</h2>
        <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
          {SERVICES.map((service, idx) => (
            <motion.div 
              key={idx}
              whileHover={{ y: -10 }}
              className="bg-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all"
            >
              <div className="text-blue-600 mb-6 inline-block p-4 bg-blue-50 rounded-xl">
                {service.icon}
              </div>
              <h3 className="text-xl font-bold mb-4">{service.title}</h3>
              <p className="text-gray-600">{service.desc}</p>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

const Stats = () => {
  const stats = [
    { label: "Dedicated Doctors", value: "10+", icon: <Users size={32}/> },
    { label: "Clinic Rooms", value: "15+", icon: <Building2 size={32}/> },
    { label: "Awards Won", value: "250+", icon: <Award size={32}/> },
    { label: "Happy Clients", value: "1500+", icon: <Star size={32}/> },
  ];

  return (
    <section className="py-20 bg-blue-900 text-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid grid-cols-2 lg:grid-cols-4 gap-8 text-center">
          {stats.map((stat, idx) => (
            <motion.div 
              key={idx}
              initial={{ opacity: 0, y: 20 }}
              whileInView={{ opacity: 1, y: 0 }}
              transition={{ delay: idx * 0.1 }}
            >
              <div className="mb-4 flex justify-center text-blue-400">{stat.icon}</div>
              <p className="text-4xl font-bold mb-2">{stat.value}</p>
              <p className="text-blue-200 uppercase tracking-widest text-sm">{stat.label}</p>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

const Appointment = () => {
  const [formData, setFormData] = useState({
    name: '',
    phone: '',
    service: 'General Checkup',
    date: '',
    message: ''
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    const text = `*New Appointment Request*%0A*Name:* ${formData.name}%0A*Phone:* ${formData.phone}%0A*Service:* ${formData.service}%0A*Preferred Date:* ${formData.date}%0A*Message:* ${formData.message}`;
    window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${text}`, '_blank');
  };

  return (
    <section id="appointment" className="py-20 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid lg:grid-cols-2 gap-12 bg-white rounded-3xl shadow-2xl overflow-hidden">
          <div className="p-8 md:p-12 lg:p-16">
            <h2 className="text-3xl font-bold mb-8">Book Your Appointment</h2>
            <form onSubmit={handleSubmit} className="space-y-6">
              <div className="grid md:grid-cols-2 gap-6">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Full Name</label>
                  <input 
                    type="text" 
                    required
                    className="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all"
                    placeholder="John Doe"
                    onChange={(e) => setFormData({...formData, name: e.target.value})}
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Phone Number</label>
                  <input 
                    type="tel" 
                    required
                    className="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all"
                    placeholder="+92 XXX XXXXXXX"
                    onChange={(e) => setFormData({...formData, phone: e.target.value})}
                  />
                </div>
              </div>
              <div className="grid md:grid-cols-2 gap-6">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Service Type</label>
                  <select 
                    className="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all"
                    onChange={(e) => setFormData({...formData, service: e.target.value})}
                  >
                    <option>General Checkup</option>
                    <option>Cosmetic Dentistry</option>
                    <option>Dental Implants</option>
                    <option>Teeth Whitening</option>
                    <option>Oral Surgery</option>
                  </select>
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">Preferred Date</label>
                  <input 
                    type="date" 
                    className="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all"
                    onChange={(e) => setFormData({...formData, date: e.target.value})}
                  />
                </div>
              </div>
              <div>
                <label className="block text-sm font-medium text-gray-700 mb-1">Your Message</label>
                <textarea 
                  rows={4} 
                  className="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all"
                  placeholder="How can we help you?"
                  onChange={(e) => setFormData({...formData, message: e.target.value})}
                ></textarea>
              </div>
              <button 
                type="submit" 
                className="w-full bg-blue-600 hover:bg-blue-700 text-white py-4 rounded-xl font-bold text-lg transition-all transform hover:scale-105 flex items-center justify-center"
              >
                Book Now <ArrowRight className="ml-2" />
              </button>
            </form>
          </div>
          <div className="bg-blue-600 p-8 md:p-12 lg:p-16 text-white flex flex-col justify-between">
            <div>
              <h3 className="text-3xl font-bold mb-8">Opening Hours</h3>
              <div className="space-y-4">
                {OPENING_HOURS.map((oh, idx) => (
                  <div key={idx} className="flex justify-between border-b border-blue-500 pb-2">
                    <span className="font-semibold">{oh.day}</span>
                    <span className={oh.time === "Closed" ? "text-red-200" : "text-blue-100"}>{oh.time}</span>
                  </div>
                ))}
              </div>
            </div>
            <div className="mt-12 bg-blue-700/50 p-6 rounded-2xl">
              <div className="flex items-center mb-4">
                <MapPin className="mr-4 text-blue-200" />
                <p className="text-sm">{ADDRESS}</p>
              </div>
              <div className="flex items-center">
                <Phone className="mr-4 text-blue-200" />
                <p className="text-sm">{PHONE_NUMBER}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
};

const Footer = () => {
  return (
    <footer id="contact" className="bg-gray-900 text-white pt-20 pb-10">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div className="col-span-1 lg:col-span-1">
            <h3 className="text-2xl font-bold text-white mb-6">الٓمٓ Dental Care</h3>
            <p className="text-gray-400 mb-6">
              Providing modern dental solutions with a focus on quality, care, and customer satisfaction in Gujranwala.
            </p>
            <div className="flex space-x-4">
              <a href="#" className="bg-gray-800 p-3 rounded-full hover:bg-blue-600 transition-colors"><Facebook size={20}/></a>
              <a href="#" className="bg-gray-800 p-3 rounded-full hover:bg-blue-600 transition-colors"><Instagram size={20}/></a>
              <a href="#" className="bg-gray-800 p-3 rounded-full hover:bg-blue-600 transition-colors"><Twitter size={20}/></a>
            </div>
          </div>
          
          <div>
            <h4 className="text-lg font-bold mb-6">Quick Links</h4>
            <ul className="space-y-4 text-gray-400">
              <li><a href="#home" className="hover:text-blue-400 transition-colors">Home</a></li>
              <li><a href="#about" className="hover:text-blue-400 transition-colors">About Us</a></li>
              <li><a href="#services" className="hover:text-blue-400 transition-colors">Services</a></li>
              <li><a href="#appointment" className="hover:text-blue-400 transition-colors">Book Appointment</a></li>
            </ul>
          </div>

          <div>
            <h4 className="text-lg font-bold mb-6">Our Services</h4>
            <ul className="space-y-4 text-gray-400">
              <li>Teeth Whitening</li>
              <li>Root Canal Treatment</li>
              <li>Dental Implants</li>
              <li>Braces & Invisalign</li>
            </ul>
          </div>

          <div>
            <h4 className="text-lg font-bold mb-6">Contact Info</h4>
            <ul className="space-y-4">
              <li className="flex items-start">
                <MapPin className="mr-4 text-blue-400 shrink-0" size={20} />
                <span className="text-gray-400">{ADDRESS}</span>
              </li>
              <li className="flex items-center">
                <Phone className="mr-4 text-blue-400 shrink-0" size={20} />
                <span className="text-gray-400">{PHONE_NUMBER}</span>
              </li>
              <li className="flex items-center">
                <Mail className="mr-4 text-blue-400 shrink-0" size={20} />
                <span className="text-gray-400">info@alamdental.pk</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div className="border-t border-gray-800 pt-10 text-center text-gray-500 text-sm">
          <p>© {new Date().getFullYear()} الٓمٓ Dental Care. All Rights Reserved.</p>
        </div>
      </div>
    </footer>
  );
};

export default function App() {
  return (
    <div className="min-h-screen bg-white">
      <Navbar />
      <Hero />
      <HighQualitySection />
      <About />
      <Services />
      <Stats />
      <Appointment />
      <Footer />
    </div>
  );
}
