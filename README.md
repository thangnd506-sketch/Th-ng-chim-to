Th-ng-chim-to
code mẫu cho tekmok4
import React, { useState } from 'react';
import { MapPin, Calendar, DollarSign, Utensils, Map, Info, User, Search, ChevronRight, Star, Clock, Phone, MessageCircle, Send, X } from 'lucide-react';

export default function VietnamTravelApp() {
  const [activeTab, setActiveTab] = useState('map');
  const [selectedRegion, setSelectedRegion] = useState(null);
  const [showPlanner, setShowPlanner] = useState(false);
  const [showChat, setShowChat] = useState(false);
  const [messages, setMessages] = useState([
    { id: 1, type: 'bot', text: 'Xin chào! 👋 Tôi là trợ lý AI của Explore Vietnam. Tôi có thể giúp gì cho bạn?' }
  ]);
  const [inputMessage, setInputMessage] = useState('');

  const regions = [
    { id: 'north', name: 'Miền Bắc', color: 'bg-emerald-500', cities: ['Hà Nội', 'Hạ Long', 'Sapa', 'Ninh Bình'] },
    { id: 'central', name: 'Miền Trung', color: 'bg-amber-500', cities: ['Đà Nẵng', 'Hội An', 'Huế', 'Phong Nha'] },
    { id: 'south', name: 'Miền Nam', color: 'bg-rose-500', cities: ['TP.HCM', 'Đà Lạt', 'Phú Quốc', 'Mũi Né'] }
  ];

  const destinations = [
    { name: 'Hà Nội', rating: 4.8, reviews: 15420, img: '🏛️', desc: 'Thủ đô ngàn năm văn hiến' },
    { name: 'Hạ Long', rating: 4.9, reviews: 12350, img: '⛰️', desc: 'Di sản thiên nhiên thế giới' },
    { name: 'Hội An', rating: 4.9, reviews: 18200, img: '🏮', desc: 'Phố cổ đẹp nhất Việt Nam' },
    { name: 'TP.HCM', rating: 4.7, reviews: 22100, img: '🏙️', desc: 'Trung tâm kinh tế sôi động' }
  ];

  const foods = [
    { name: 'Phở', price: '30,000 - 60,000₫', type: 'Must-try', img: '🍜' },
    { name: 'Bánh mì', price: '15,000 - 25,000₫', type: 'Must-try', img: '🥖' },
    { name: 'Bún chả', price: '40,000 - 70,000₫', type: 'Popular', img: '🍲' },
    { name: 'Cà phê', price: '20,000 - 40,000₫', type: 'Popular', img: '☕' }
  ];

  const quickQuestions = [
    '🏨 Khách sạn nào tốt ở Hà Nội?',
    '🍜 Quán phở nổi tiếng ở Sài Gòn?',
    '✈️ Giá vé máy bay từ Hà Nội đi Đà Nẵng?',
    '🌤️ Thời tiết Việt Nam tháng này?'
  ];

  const handleSendMessage = () => {
    if (!inputMessage.trim()) return;

    const userMsg = {
      id: messages.length + 1,
      type: 'user',
      text: inputMessage
    };
    
    setMessages([...messages, userMsg]);
    setInputMessage('');

    setTimeout(() => {
      const botResponse = {
        id: messages.length + 2,
        type: 'bot',
        text: getBotResponse(inputMessage)
      };
      setMessages(prev => [...prev, botResponse]);
    }, 1000);
  };

  const getBotResponse = (question) => {
    const q = question.toLowerCase();
    if (q.includes('khách sạn') || q.includes('hotel')) {
      return 'Một số khách sạn được đánh giá cao:\n\n🏨 Hà Nội: Sofitel Legend Metropole, Pan Pacific\n🏨 TP.HCM: Park Hyatt, The Reverie\n🏨 Đà Nẵng: Fusion Maia, InterContinental\n\nBạn muốn tôi tìm khách sạn theo ngân sách cụ thể không?';
    } else if (q.includes('phở') || q.includes('ăn')) {
      return 'Một số quán phở nổi tiếng:\n\n🍜 Hà Nội: Phở Thìn, Phở Gia Truyền\n🍜 TP.HCM: Phở Hòa, Phở 2000\n\nGiá trung bình: 40,000 - 80,000₫\nThời gian mở cửa: 6:00 - 22:00';
    } else if (q.includes('vé máy bay') || q.includes('flight')) {
      return 'Giá vé máy bay nội địa:\n\n✈️ Hà Nội - TP.HCM: 800,000 - 2,500,000₫\n✈️ Hà Nội - Đà Nẵng: 500,000 - 1,800,000₫\n✈️ TP.HCM - Phú Quốc: 600,000 - 2,000,000₫\n\n💡 Tip: Đặt trước 2-3 tháng để có giá tốt!';
    } else if (q.includes('thời tiết') || q.includes('weather')) {
      return 'Thời tiết Việt Nam (tháng 12):\n\n☀️ Miền Bắc: 15-20°C, se lạnh, khô\n🌤️ Miền Trung: 20-25°C, nắng đẹp\n☀️ Miền Nam: 25-30°C, nóng ẩm\n\n🎒 Nên mang áo khoác nếu đi miền Bắc!';
    } else {
      return 'Tôi có thể giúp bạn với:\n\n📍 Gợi ý địa điểm du lịch\n🍜 Tìm nhà hàng, quán ăn\n🏨 Đề xuất khách sạn\n🚗 Hướng dẫn di chuyển\n💰 Ước tính chi phí\n📱 Hướng dẫn SIM, 4G\n\nBạn muốn hỏi về điều gì?';
    }
  };

  const handleQuickQuestion = (question) => {
    setInputMessage(question.substring(2).trim());
  };

  return (
    <div className="min-h-screen bg-gray-50 pb-20">
      {/* Header */}
      <div className="bg-gradient-to-r from-emerald-600 to-teal-600 text-white p-4 sticky top-0 z-50 shadow-lg">
        <div className="flex items-center justify-between mb-3">
          <div>
            <h1 className="text-xl font-bold">Explore Vietnam</h1>
            <p className="text-xs text-emerald-100">Your AI Travel Companion</p>
          </div>
          <button className="bg-white/20 p-2 rounded-full">
            <User size={20} />
          </button>
        </div>
        
        {/* Search Bar */}
        <div className="bg-white/95 rounded-full flex items-center px-4 py-2 shadow-md">
          <Search size={18} className="text-gray-400 mr-2" />
          <input 
            type="text" 
            placeholder="Tìm địa điểm, món ăn..." 
            className="flex-1 bg-transparent text-gray-800 outline-none text-sm"
          />
        </div>
      </div>

      {/* Main Content */}
      <div className="p-4">
        {activeTab === 'map' && (
          <>
            {/* Interactive Map Section */}
            <div className="bg-white rounded-2xl shadow-md p-4 mb-4">
              <h2 className="text-lg font-bold text-gray-800 mb-3 flex items-center">
                <Map className="mr-2 text-emerald-600" size={20} />
                Bản đồ tương tác
              </h2>
              
              {/* Simplified Vietnam Map */}
              <div className="relative bg-gradient-to-b from-blue-50 to-blue-100 rounded-xl p-6 mb-4 h-80">
                <div className="absolute inset-0 flex flex-col justify-between p-4">
                  {regions.map((region, idx) => (
                    <button
                      key={region.id}
                      onClick={() => setSelectedRegion(region)}
                      className={`${region.color} text-white rounded-xl p-4 shadow-lg transform transition hover:scale-105 active:scale-95`}
                    >
                      <div className="font-bold text-lg">{region.name}</div>
                      <div className="text-xs opacity-90">{region.cities.length} địa điểm</div>
                    </button>
                  ))}
                </div>
              </div>

              {selectedRegion && (
                <div className="bg-gradient-to-r from-gray-50 to-gray-100 rounded-xl p-4 border-l-4 border-emerald-500">
                  <h3 className="font-bold text-gray-800 mb-2">{selectedRegion.name}</h3>
                  <div className="flex flex-wrap gap-2">
                    {selectedRegion.cities.map(city => (
                      <span key={city} className="bg-white px-3 py-1 rounded-full text-sm text-gray-700 shadow-sm">
                        {city}
                      </span>
                    ))}
                  </div>
                </div>
              )}
            </div>

            {/* AI Trip Planner CTA */}
            <button 
              onClick={() => setShowPlanner(true)}
              className="w-full bg-gradient-to-r from-emerald-500 to-teal-500 text-white rounded-2xl p-4 shadow-lg mb-4 flex items-center justify-between active:scale-95 transform transition"
            >
              <div className="flex items-center">
                <div className="bg-white/20 p-3 rounded-xl mr-3">
                  <Calendar size={24} />
                </div>
                <div className="text-left">
                  <div className="font-bold">AI Trip Planner</div>
                  <div className="text-xs text-emerald-100">Lập lộ trình tự động</div>
                </div>
              </div>
              <ChevronRight size={20} />
            </button>

            {/* Top Destinations */}
            <div className="mb-4">
              <div className="flex items-center justify-between mb-3">
                <h2 className="text-lg font-bold text-gray-800">Điểm đến phổ biến</h2>
                <button className="text-emerald-600 text-sm font-medium">Xem tất cả</button>
              </div>
              
              <div className="space-y-3">
                {destinations.map(dest => (
                  <div key={dest.name} className="bg-white rounded-xl shadow-md overflow-hidden flex">
                    <div className="w-24 h-24 bg-gradient-to-br from-emerald-400 to-teal-500 flex items-center justify-center text-4xl">
                      {dest.img}
                    </div>
                    <div className="flex-1 p-3">
                      <h3 className="font-bold text-gray-800">{dest.name}</h3>
                      <p className="text-xs text-gray-500 mb-2">{dest.desc}</p>
                      <div className="flex items-center text-xs text-gray-600">
                        <Star size={12} className="text-amber-400 fill-amber-400 mr-1" />
                        <span className="font-medium">{dest.rating}</span>
                        <span className="mx-1">•</span>
                        <span>{dest.reviews.toLocaleString()} reviews</span>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            </div>
          </>
        )}

        {activeTab === 'food' && (
          <div>
            <h2 className="text-lg font-bold text-gray-800 mb-3 flex items-center">
              <Utensils className="mr-2 text-emerald-600" size={20} />
              Khám phá ẩm thực
            </h2>
            
            <div className="grid grid-cols-2 gap-3">
              {foods.map(food => (
                <div key={food.name} className="bg-white rounded-xl shadow-md p-4">
                  <div className="text-5xl mb-2 text-center">{food.img}</div>
                  <h3 className="font-bold text-gray-800 text-center mb-1">{food.name}</h3>
                  <div className="text-xs text-center mb-2">
                    <span className="bg-emerald-100 text-emerald-700 px-2 py-1 rounded-full font-medium">
                      {food.type}
                    </span>
                  </div>
                  <p className="text-xs text-gray-600 text-center">{food.price}</p>
                </div>
              ))}
            </div>
          </div>
        )}

        {activeTab === 'guide' && (
          <div>
            <h2 className="text-lg font-bold text-gray-800 mb-3 flex items-center">
              <Info className="mr-2 text-emerald-600" size={20} />
              Vietnam 101
            </h2>
            
            <div className="space-y-3">
              {[
                { title: 'SIM Card & 4G', desc: 'Viettel, Vinaphone, Mobifone', icon: '📱' },
                { title: 'Đổi tiền', desc: 'Nơi đổi uy tín & tỷ giá tốt', icon: '💰' },
                { title: 'Grab & Be', desc: 'Hướng dẫn đặt xe', icon: '🚗' },
                { title: 'Tiếng Việt cơ bản', desc: 'Từ vựng & phát âm', icon: '🗣️' },
                { title: 'Số khẩn cấp', desc: 'Police, Hospital, Embassy', icon: '🚨' }
              ].map(item => (
                <div key={item.title} className="bg-white rounded-xl shadow-md p-4 flex items-center">
                  <div className="text-3xl mr-4">{item.icon}</div>
                  <div className="flex-1">
                    <h3 className="font-bold text-gray-800">{item.title}</h3>
                    <p className="text-xs text-gray-500">{item.desc}</p>
                  </div>
                  <ChevronRight size={18} className="text-gray-400" />
                </div>
              ))}
            </div>
          </div>
        )}
      </div>

      {/* Bottom Navigation */}
      <div className="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 px-4 py-2 flex justify-around shadow-lg">
        {[
          { id: 'map', icon: Map, label: 'Bản đồ' },
          { id: 'food', icon: Utensils, label: 'Ẩm thực' },
          { id: 'guide', icon: Info, label: 'Hướng dẫn' },
          { id: 'profile', icon: User, label: 'Tài khoản' }
        ].map(tab => (
          <button
            key={tab.id}
            onClick={() => setActiveTab(tab.id)}
            className={`flex flex-col items-center py-2 px-3 rounded-lg transition ${
              activeTab === tab.id 
                ? 'text-emerald-600 bg-emerald-50' 
                : 'text-gray-500'
            }`}
          >
            <tab.icon size={22} />
            <span className="text-xs mt-1 font-medium">{tab.label}</span>
          </button>
        ))}
      </div>

      {/* AI Planner Modal */}
      {showPlanner && (
        <div className="fixed inset-0 bg-black/50 z-50 flex items-end">
          <div className="bg-white rounded-t-3xl w-full p-6 max-h-[90vh] overflow-y-auto">
            <div className="flex justify-between items-center mb-4">
              <h2 className="text-xl font-bold text-gray-800">AI Trip Planner</h2>
              <button 
                onClick={() => setShowPlanner(false)}
                className="text-gray-500 text-2xl"
              >×</button>
            </div>
            
            <div className="space-y-4">
              <div>
                <label className="text-sm font-medium text-gray-700 mb-2 block">Thời gian</label>
                <div className="flex gap-2">
                  <input type="date" className="flex-1 border border-gray-300 rounded-lg px-3 py-2 text-sm" />
                  <input type="date" className="flex-1 border border-gray-300 rounded-lg px-3 py-2 text-sm" />
                </div>
              </div>
              
              <div>
                <label className="text-sm font-medium text-gray-700 mb-2 block">Ngân sách (VND)</label>
                <select className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm">
                  <option>Tiết kiệm ({"<"}5 triệu/người)</option>
                  <option>Trung bình (5-10 triệu/người)</option>
                  <option>Cao cấp ({">"}10 triệu/người)</option>
                </select>
              </div>
              
              <div>
                <label className="text-sm font-medium text-gray-700 mb-2 block">Sở thích</label>
                <div className="flex flex-wrap gap-2">
                  {['Văn hóa', 'Thiên nhiên', 'Ẩm thực', 'Mạo hiểm', 'Nghỉ dưỡng'].map(tag => (
                    <button key={tag} className="bg-emerald-100 text-emerald-700 px-3 py-1 rounded-full text-sm">
                      {tag}
                    </button>
                  ))}
                </div>
              </div>
              
              <button className="w-full bg-gradient-to-r from-emerald-500 to-teal-500 text-white py-3 rounded-xl font-bold shadow-lg active:scale-95 transform transition">
                🤖 Tạo lộ trình AI
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
